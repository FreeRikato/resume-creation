# Architecture & System Design

## 1. Walk me through your agent pipeline end-to-end — from receiving a question to returning SQL. What are the phases and why did you structure them that way?

```
Question + Schema ID
  ↓
Schema DDL formatter (full DDL, no retrieval)
  ↓
Jaccard few-shot selector → top-2 from synthetic exemplar bank
  ↓
LLM: {reasoning, sql, confidence}
  ↓
SQLite dry-run validation
  ↓ (on error only)
Single repair call with error message
  ↓
Final SQL
```

**Phase 1 — Prompt Construction:**
The schema ID maps to a SQL DDL file on disk (`schemas/{schema_id}.sql`). The entire DDL is read and injected into the prompt verbatim — no pruning at this scale. Simultaneously, two similar examples are retrieved from an in-memory example bank via Jaccard word-overlap similarity. These are prepended to the prompt as few-shot examples.

**Phase 2 — LLM Call:**
A single `callLLM` call sends the full prompt (schema + examples + question + output format instructions) to the configured provider (OpenAI, Anthropic, MiniMax, or Ollama). The model returns structured JSON with `reasoning`, `sql`, and `confidence` fields. This phase is the primary latency driver (~1,600ms for gpt-5.4-mini).

**Phase 3 — Repair Loop:**
The generated SQL is immediately executed against an in-memory SQLite sandbox via `better-sqlite3`. If SQLite throws (syntax error, unknown column, schema mismatch), the error message is appended to the original conversation context and a single retry call is made to the same model. If the retry also fails, the original broken SQL is returned — the grader will record the failure.

**Why 3 phases?** Separating prompt construction from LLM execution means each phase can be independently optimized, replaced, or instrumented. Prompt changes don't require touching the LLM calling code. Repair is isolated so it only fires on the error path, keeping the normal-case latency predictable. The phase boundary also makes ablation clean — you can run the same prompt through `callLLMPlain` (ablation) vs `callLLM` (full) without changing anything else.

---

## 2. You chose a 3-phase pipeline: prompt construction → LLM call → repair. What did you consider but reject? For example, why not a multi-agent decomposition or a plan-and-execute approach?

**Rejected: Multi-agent decomposition** — splitting into separate "planner" and "coder" agents was considered. The failure cases (saas-008, ecom-002) showed that the hard part is either business logic (subscription accounting) or column selection — neither of which a separate planner agent would solve without the same domain knowledge. Multi-agent adds latency (two LLM calls per step), coordination overhead, and the risk that the planner and coder disagree on schema interpretation.

**Rejected: Plan-and-execute** — a loop where the agent plans, executes a partial query, reviews the intermediate result, then continues. This is common in agents for complex tasks but adds 2-4x latency per query and complicates the evaluation harness. For embedded analytics where p95 < 3s is a product requirement, plan-and-execute is too slow.

**Rejected: Retrieval-Augmented Generation (RAG) for schema** — at 6-7 tables per schema (50-120 lines of DDL), full schema injection fits comfortably in context. RAG was explicitly deferred until schemas grow to 50+ tables. The current architecture deliberately avoids the complexity of embedding generation, vector storage, and approximate nearest-neighbor search until there's a demonstrated need.

**What was kept:** The 3-phase linear pipeline is the minimum viable structure that separates concerns, allows ablation, and stays within latency budget. Each phase is a pure function (prompt → messages, messages → LLM result, SQL + error → repaired SQL) making testing and composition straightforward.

---

## 3. Your agentFn and ablationFn are nearly identical except for the output format. Why not a single function with a flag? Was this a deliberate seam or incidental duplication?

**Deliberate seam.** The `agentFn` / `ablationFn` split is an intentional architectural boundary, not copy-paste oversight.

The two functions differ in exactly one dimension: the prompt builder (`buildPrompt` vs `buildPromptPlain`) and the LLM call variant (`callLLM` vs `callLLMPlain`). These two variants represent two distinct experimental configurations:

- **agentFn (full)**: Structured JSON output `{reasoning, sql, confidence}`, JSON parse with fallback chain
- **ablationFn (ablation)**: Plain SQL code block, raw SELECT extraction

Running them as separate functions means each can be invoked independently by `run-eval.ts` via the `AGENT_MAP` lookup:

```typescript
const AGENT_MAP: Record<string, AgentFn> = {
  baseline: baselineAgent,
  agent: improvedAgent,    // calls agentFn
  ablation: ablationFn,   // calls ablationFn
};
```

A single function with a flag would couple the configuration to the implementation and prevent the clean separation needed for running multiple configurations in the same experiment process. It would also make it harder to independently profile, instrument, or swap one variant without affecting the other.

The duplication is acceptable because the divergence is semantic (different output formats, different parse strategies) rather than algorithmic. Both follow the identical phase structure; only the transport layer differs. If the divergence grows (e.g., a third format), the pattern would be to extract a shared skeleton and parameterize the differing steps.

---

## 4. The agent receives the full schema DDL on every call. What's the latency/cost implication of this at scale with 500 tables? At what schema size would you add retrieval, and what would that look like?

**Current scale:** Each schema here is 50-120 lines of DDL across 6-7 tables. At ~15 tokens per line of SQL, that's roughly 1,000-1,800 prompt tokens per call — about 15-25% of gpt-5.4-mini's context window and a minor fraction of per-call cost.

**At 500 tables:** A realistic 500-column PostgreSQL schema with adequate indexes, comments, and constraints could be 10,000-30,000 tokens. At current pricing for gpt-5.4-mini ($0.75/1M input tokens), that's $0.0075-$0.022 per query — roughly 2-5x the current per-query cost. Latency also increases because larger prompts take longer to process (both by the API and by the model).

**Threshold for retrieval:** The practical limit before retrieval becomes necessary is around 30-50 tables or ~3,000-5,000 tokens of schema. Beyond that, the model begins to suffer from "lost in the middle" syndrome where relevant columns are ignored in favor of prominent ones, and per-query cost becomes material.

**What retrieval would look like:**
1. **Column-level chunking**: Parse each table's DDL separately; store columns, indexes, and foreign key relationships as individual chunks with embeddings
2. **Hybrid retrieval**: Combine BM25 (fast keyword match on column/table names) with embedding similarity. BM25 handles exact token matches ("revenue", "MRR"); embeddings handle semantic similarity ("money" → "total_cents")
3. **Question → retrieval → prompt**: Parse the user's question, retrieve the top-K relevant chunks (tables + columns), inject only those into the prompt alongside the question
4. **Latency budget**: Schema retrieval should add <50ms. If it adds 100ms+, the retrieval itself becomes the bottleneck and you'd need async retrieval with streaming response

The current architecture already has the retrieval interface defined (`selectFewShots` returns `FewShotExample[]`), making it straightforward to add a parallel retrieval pass for schema columns when needed.

---

## 5. You have a registry-based singleton sandbox (getSandboxDb). What breaks if two eval runs happen concurrently? How would you fix it?

```typescript
const registry: Registry = {
  ecommerce: undefined,
  saas_billing: undefined,
  support_tickets: undefined,
};

export function getSandboxDb(schemaId: SchemaId): DB {
  if (registry[schemaId]) return registry[schemaId];
  // creates, seeds, stores
  registry[schemaId] = db;
  return db;
}
```

**What breaks:** The module-level `registry` is shared state across all calls within a single Node.js process. If two eval runs execute concurrently (e.g., `Promise.all` over cases, or two separate `run-eval.ts` processes sharing the same import):

1. **State corruption**: Run A calls `getSandboxDb("ecommerce")`, gets a handle to an in-memory SQLite DB with seed data. Run B simultaneously calls `resetSandbox("ecommerce")`, which closes and recreates the DB. Run A's in-flight SQL query now executes against a closed handle or a freshly-seeded DB that lost Run A's state assumptions.

2. **Race condition**: Both runs check `registry[schemaId]` simultaneously, find `undefined`, and both create new DB instances. The second overwrites the first in the registry, but the first still holds a reference to its own instance. You now have two independent SQLite processes with divergent state.

3. **Test isolation violation**: The eval suite depends on the sandbox DB having predictable seed data. Concurrent access means queries from Run A may see or modify state that affects Run B's results, breaking eval reproducibility.

**Fix options (in order of implementation complexity):**

**Option A — Process isolation (simplest):** Run each eval configuration in a separate Node.js process. The module registry is per-process, so concurrent runs get independent registries automatically. This is already partially supported via `run-eval.ts` being invoked as a CLI tool.

**Option B — Per-process sandbox creation:** Change `run-eval.ts` to spawn a child process per schema or per case, ensuring complete isolation. Adds IPC overhead but is the cleanest production approach.

**Option C — Make the registry process-aware:** Store the process PID in the registry key: `registry[`${process.pid}:${schemaId}`]`. This allows a single process to manage multiple sandboxes without collision. More complex but enables concurrent test execution within one process.

**Option D — Factory pattern with explicit lifecycle:** Replace the module-level singleton with an explicit `SandboxManager` class that is instantiated per-run, with `create()`, `reset()`, and `close()` methods passed explicitly through the call stack. Most robust but requires changing function signatures throughout.

For the current eval harness (sequential for-of loop, single process), the singleton is fine. The fix for concurrent production use is Option B or Option D.

---

## 6. Explain the data flow from evalset.jsonl → grader.ts → run-eval.ts → experiments/*.json. Where could this pipeline fail silently?

```
evalset.jsonl
    ↓  (readFileSync, split("\n"), JSON.parse)
run-eval.ts (loadEvalSet)
    ↓  (for...of sequential loop, calls agentFn)
Agent Case Results (in-memory array of CaseRunRecord)
    ↓  (grade() per case)
Grader Results (GraderResult: {passed, goldResult, predictedResult, error?})
    ↓  (writeFileSync)
experiments/{agent}-run.json (RunSummary JSON)
```

**Where silent failures occur:**

1. **evalset.jsonl → loadEvalSet**: `JSON.parse` on a malformed line silently returns the last valid record and skips the bad one. If one line is truncated or has a trailing comma, the split produces an empty string for that segment, `filter(Boolean)` removes it, and no error is raised. The eval runs with N-1 cases and reports N cases — silently incomplete.

2. **agentFn → Agent Case Result**: If `callLLM` throws a non-200 API error (rate limit, auth failure), `agentFn` catches it and returns `{generated_sql: null, raw_response: String(e), ...}`. The error is logged to console but the case continues — the `grader_error` field records `"AGENT_ERROR: ..."` so it's not silent. However, if the API returns 200 with malformed JSON in the response body, `parseAgentResponse` throws and the outer catch in `agentFn` also returns an error result.

3. **grade() → GraderResult**: `grade` executes both gold and predicted SQL. If the **gold SQL** itself throws (the `GOLD_SQL_ERROR` path), this is a test data quality problem — it indicates the gold SQL doesn't match the schema. This failure mode is silent in the sense that the experiment runs and the case fails, but the root cause (bad test data) isn't surfaced in the experiment JSON except as a string. Someone reading `experiments/main-run.json` sees `"goldResult": []` but may not understand this is a data problem, not an agent problem.

4. **experiments/*.json write**: `writeFileSync` is called once at the end of `runEval`. If the process crashes or OOMs before this write, all in-memory results are lost. This is a silent data loss risk for long-running eval batches.

5. **Silent semantic failures**: The grader only compares result sets. A query that returns syntactically valid SQL with semantically wrong results (e.g., JOIN on the wrong key, missing a WHERE clause) passes the dry-run and the grader — there's no mechanism to catch it without the gold answer. This is fundamental to the black-box evaluation approach and is the most dangerous silent failure mode in production.

**Remediation:**
- Add JSONL validation step before loading (count lines, validate each JSON object)
- Write experiment JSON incrementally, not only at end-of-run
- Add a `GOLD_SQL_ERROR` count to the `RunSummary` to surface test data issues explicitly
- Consider adding a schema validation pass that verifies all gold SQL queries execute without error before running any experiments
