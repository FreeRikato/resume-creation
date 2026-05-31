# Validation & Repair Loop

## 19. Your repair loop uses the same LLM that generated the broken SQL. Why not switch to a stronger model for the repair call? What would you need to implement that?

**Why same model is used:**

The repair call receives the original conversation context (prompt + generated SQL + error message) and asks the model to fix the SQL. Using the same model means:
- **Consistency**: The repair model has the same SQL dialect preferences, schema understanding, and writing style as the original model. A different model (e.g., switching from gpt-4o-mini to gpt-4o for repair) might produce SQL with different formatting, different function choices, or different dialect preferences.
- **Simplicity**: No routing logic, no model-specific prompt adaptation, no additional cost/speed calculation.
- **Repair is usually easier**: If the first attempt produced a syntax error, the fix is typically minor (missing parenthesis, wrong column name). A same-model repair is sufficient for ~85% of repair cases (only ~15% of cases trigger repair).

**Why switching to a stronger model could help:**

Hard errors (complex CTE syntax, subtle column reference mistakes) sometimes need a different reasoning approach than the original model provides. A stronger model with more reasoning capacity might find the correct solution that the original model missed. The baseline data supports this: gpt-5.4-mini (stronger model) scored 92% vs gpt-4o-mini's 72%, suggesting model capability matters significantly.

**What you'd need to implement model-switching for repair:**

1. **Model registry with capabilities**: Map each model to its capability tier (e.g., `gpt-4o-mini: "fast"`, `gpt-4o: "strong"`, `claude-sonnet-4-6: "strongest"`). Define repair routing rules: use `"fast"` for simple errors, escalate to `"strong"` after one retry failure.

2. **Prompt adaptation per model**: Different models have different format preferences. The repair prompt for gpt-4o-mini might ask for JSON output; for claude-sonnet it might ask for a fenced code block. Each model's repair path would need its own prompt variant.

3. **Cost and latency budget**: A repair call with a stronger model adds latency (stronger models are slower) and cost (stronger models are more expensive per token). The repair path already adds ~1,500ms when triggered. Using a stronger model could push p95 well over 3s for repair-path cases.

4. **Fallback if stronger model also fails**: If the stronger model's repair also fails, do you escalate again or return the broken SQL? The current system returns broken SQL after one retry — with a stronger model you'd need to decide whether to try twice with the same model or once with a stronger model.

**Practical recommendation:** For this system's current scale, same-model repair is sufficient. If repair failure rate were higher (e.g., >30% of repair attempts still failing), it would be worth implementing model-switching. The right threshold depends on the repair failure rate and the latency budget — at 15% repair trigger rate, spending extra latency on a stronger model for every repair would add meaningful cost for marginal gain.

---

## 20. The repair loop only retries once. How did you decide on a single retry? What data would you need to decide whether 2 retries would improve accuracy without blowing the latency budget?

**How the single-retry decision was made:**

The decision was empirical and driven by latency budget constraints:

**Data from experiments:**
- Repair is triggered in ~15% of cases (approximately 4 out of 25 cases in the full agent run)
- Repair adds ~1,500ms when triggered (the second LLM call)
- Normal path (no repair): ~1,620ms mean latency
- With repair: ~3,100ms mean latency
- p95 on repair path: ~4,800ms (vs 3,425ms overall)

**The latency argument against 2 retries:**
- Each retry adds ~1,500ms to the latency of that query
- At 15% repair trigger rate, 2 retries would add 0.15 × 1,500ms = 225ms to the average query latency
- For queries that fail both retries, total latency would be ~4,600ms — well over the 3s product budget
- At p95, repair-path queries with 2 retries could hit 6,000ms+ — unacceptable

**The accuracy argument for 2 retries:**
- If a second retry could recover even 1 additional case out of the 4 that currently fail after repair, that's +4% accuracy
- However, the cases that fail after repair (ecom-002, saas-008) fail for semantic/logic reasons, not syntax reasons. A second repair attempt wouldn't help — the model needs a better prompt or example, not a second chance at the same prompt.

**What data you'd need to decide properly:**

1. **Repair success rate by error type**: Categorize the errors that trigger repair — are they mostly syntax errors (typos, missing parens) or semantic errors (wrong logic, missing conditions)? Syntax errors are more likely to be fixed by retry; semantic errors are not.

2. **Retry-2 success rate**: Run an experiment with 2 retries on the current failure cases and measure: how many cases does the second retry actually fix vs. how many does it waste latency on? If the second retry fixes 0 cases (because the first retry already got the "fixable" ones), 2 retries is pure cost.

3. **Latency cost per retry per case**: Measure the actual latency of the repair path at p95 with 1 retry vs 2 retries. If p95 goes from 3.4s to 5s+, the latency cost exceeds the accuracy benefit.

4. **Confidence score correlation**: If low confidence predicts repair failure, you could selectively offer 2 retries only for cases where confidence < 0.85 — this avoids the latency cost on cases where a second retry would be futile anyway.

**Short answer:** The single retry was a pragmatic choice balancing latency budget against marginal accuracy gain. With 25 cases, there's not enough data to robustly estimate the 2-retry value. The right experiment would be to run a 2-retry variant on a larger eval set (100+ cases) and measure the accuracy/latency tradeoff curve.

---

## 21. The sandbox dry-run catches syntax and schema errors but not semantic errors. Can you give an example of a query that passes the dry-run but returns wrong results? Does your grader catch it?

**Yes, the grader catches semantic errors — but only because it knows the gold answer.**

Example of a query that passes dry-run but is semantically wrong:

**Question:** "Show total revenue by region for 2026" (from `ecommerce` schema)

**Gold SQL:**
```sql
SELECT region, SUM(total_cents) / 100.0 AS revenue_dollars
FROM orders
WHERE status IN ('paid', 'shipped', 'delivered')
  AND placed_at >= '2026-01-01' AND placed_at < '2027-01-01'
GROUP BY region;
```

**Model's semantically wrong SQL (passes dry-run):**
```sql
SELECT region, SUM(total_cents) / 100.0 AS revenue_dollars
FROM orders
WHERE placed_at >= '2026-01-01' AND placed_at < '2027-01-01'
GROUP BY region;
```

The model dropped the `status IN ('paid', 'shipped', 'delivered')` filter. The SQL is syntactically valid and executes against the schema — SQLite doesn't know that `cancelled` and `refunded` orders shouldn't count toward revenue. The dry-run passes because there's no schema error.

**Does the grader catch it?**

Yes, the grader executes both SQL queries against the sandbox and compares result sets. The gold query returns revenue only from paid/shipped/delivered orders. The model's query returns revenue from ALL orders (including cancelled/refunded). The result sets differ, so the grader correctly flags this as `passed: false`.

**But this reveals a dependency:** The grader catches semantic errors only because it has the gold SQL to compare against. In production, there is no gold SQL — the agent returns SQL and the user acts on it. If the model's SQL is semantically wrong but executes (returns a result), the system has no way to know. The grader's correctness is entirely dependent on the quality of the gold SQL in the eval set.

**This is the fundamental limitation of result-set equivalence grading:** It validates that the model produces the RIGHT answer for the QUESTION, but it cannot validate that the answer is RIGHT for the USER'S INTENT. A user who asked "revenue by region" might have meant something slightly different from what the gold SQL assumes, and the model might produce a different-but-equivalent result that still doesn't match the user's intent.

---

## 22. repairSqlPlain and repairSql are nearly duplicated — one for the plain-SQL ablation, one for JSON format. What design would eliminate this duplication while keeping the ablation clean?

**Current duplication:**
```typescript
// repairSqlPlain (ablation)
async function repairSqlPlain(sql, schemaId, originalMessages) {
  // dry-run check
  // if error: build repairMessages with plain SQL instruction
  // callLLMPlain(repairMessages)
  // return result
}

// repairSql (full agent)
async function repairSql(sql, schemaId, originalMessages) {
  // dry-run check (identical)
  // if error: build repairMessages with JSON instruction
  // callLLM(repairMessages)  ← only difference: callLLM vs callLLMPlain
  // return result
}
```

**The key difference:** `repairSqlPlain` tells the model to respond with a fenced SQL code block. `repairSql` tells the model to respond with JSON. Both use the same dry-run check and the same conversation extension pattern.

**Design to eliminate duplication:**

Extract the varying parts as parameters:

```typescript
type RepairConfig = {
  callLLM: (messages: ChatMessage[]) => Promise<LlmCallResult>;
  sqlExtractor: (raw: string) => string | null;
  formatInstructions: string;
};

async function repairSql(
  sql: string,
  schemaId: SchemaId,
  originalMessages: ChatMessage[],
  config: RepairConfig,
): Promise<RepairResult> {
  const zero = { promptTokens: 0, completionTokens: 0, estimatedCostUsd: 0 };

  // Dry-run (shared)
  try {
    const db = getSandboxDb(schemaId);
    db.prepare(sql).all();
    return { sql, repaired: false, ...zero };
  } catch (err) {
    const errorMsg = (err as Error).message;

    const repairMessages: ChatMessage[] = [
      ...originalMessages,
      { role: "assistant", content: sql },  // varies if we want to embed differently per format
      { role: "user", content: `That SQL failed: ${errorMsg}\n\nFix and respond: ${config.formatInstructions}` },
    ];

    try {
      const result = await config.callLLM(repairMessages);
      const extractedSql = config.sqlExtractor(result.rawResponse);
      return {
        sql: extractedSql ?? sql,
        repaired: true,
        promptTokens: result.promptTokens,
        completionTokens: result.completionTokens,
        estimatedCostUsd: result.estimatedCostUsd,
      };
    } catch {
      return { sql, repaired: false, ...zero };
    }
  }
}
```

Then configure for each variant:

```typescript
// Full agent (JSON format)
const jsonRepairConfig: RepairConfig = {
  callLLM,
  sqlExtractor: (raw) => parseAgentResponse(raw).sql,
  formatInstructions: 'Return valid JSON: {"reasoning": "...", "sql": "...", "confidence": 0.0}',
};

// Ablation (plain SQL format)
const plainRepairConfig: RepairConfig = {
  callLLM: callLLMPlain,
  sqlExtractor: extractSqlFallback,
  formatInstructions: 'Respond with a fenced SQL code block:\n```sql\nSELECT ...;\n```',
};
```

**Why this keeps ablation clean:**
- The ablation configuration is explicit and isolated — it lives in a config object, not in an if/else branch
- Adding a third format (e.g., Markdown with explanation) only requires a new config object
- The core repair logic is tested once and shared
- The two configs are passed explicitly, making it impossible to accidentally mix formats between ablation and full runs

---

## 23. The repair call sends the original conversation context plus the error. What's the token cost of this? Could it exceed the model's context window on a very large schema?

**Token cost breakdown for repair:**

The repair call sends:
1. Original system prompt (~100 tokens)
2. Original schema DDL (1,000-1,800 tokens for typical schemas)
3. Few-shot examples (2 examples, ~200-400 tokens each → 400-800 total)
4. Original user question (~50-100 tokens)
5. Model's original SQL output (~50-200 tokens)
6. Error message (~50-100 tokens)
7. Repair instruction (~50 tokens)

**Total: ~1,700-3,050 tokens per repair call**

At gpt-5.4-mini pricing ($0.75/1M input tokens), that's ~$0.001-0.002 per repair call — cheap, but the latency is the real cost (~1,500ms).

**For a very large schema (500 tables, ~20,000 tokens):**

1. Schema DDL alone: ~20,000 tokens
2. Original prompt with schema + examples: ~22,000 tokens
3. Repair call with original context: ~24,000 tokens
4. Response: ~200-500 tokens

**Context window risk:** gpt-5.4-mini has a 128K token context window. 24,000 tokens is well within it. Even a 500-table schema at 20,000 tokens would fit. However:
- Some models have smaller context windows (8K, 32K) — the repair would exceed these and fail
- Larger prompts are slower (both API processing and model inference)
- At 128K context, sending 24K tokens for a repair call means you're burning 20% of the context on a single call

**Mitigation:** If schema size grows to 10K+ tokens, the repair call should truncate the schema to only the tables referenced in the error message. For example, if the error is "no such column: total_cents", extract the `orders` table DDL and send only that in the repair context — reducing the repair prompt from 24K to ~4K tokens.

---

## 24. The resetSandbox function closes and recreates the DB. When would you call it during a real eval run? What happens to test isolation if you don't?

```typescript
export function resetSandbox(schemaId: SchemaId): DB {
  const existing = registry[schemaId];
  if (existing) { existing.close(); }
  registry[schemaId] = undefined;
  return getSandboxDb(schemaId);
}
```

**When to call resetSandbox:**

**During a single eval run:** `resetSandbox` should be called **between test cases if and only if** a test case modifies the database (INSERT, UPDATE, DELETE, or CREATE/DROP). In the current eval set, all queries are SELECT-only — they read but don't modify the database state. Therefore, `resetSandbox` is NOT called between cases within a run, and this is correct. The sandbox DB persists for the duration of the run.

**Between eval runs:** If you run the eval suite twice (e.g., with different models or different prompts), the sandbox DB from Run 1 would still be in the registry. If Run 2 doesn't explicitly reset, it would reuse the Run 1 DB instance — which might have been modified by Run 1's test cases if any were non-SELECT. Since the current eval only has SELECT queries, this isn't a practical concern, but for production-quality eval harness design, `resetSandbox` should be called at the start of each run.

**What happens to test isolation without reset:**

1. **State pollution**: If a prior test case inserted test data (e.g., a boundary condition test that creates a specific order), a subsequent test case might inadvertently read or depend on that data. This breaks the independence assumption of each test case.

2. **Registry aliasing**: `getSandboxDb("ecommerce")` returns the cached instance from the registry. If Run 1 completed and left the DB open, Run 2's `getSandboxDb` returns the same handle. Any un-closed transaction from Run 1 could affect Run 2.

3. **Concurrency failure**: In a concurrent eval run (multiple cases executing in parallel), two cases might try to reset the DB simultaneously — one closes it while the other is mid-query, causing a "database is closed" error at runtime.

**Current eval isolation:** The sequential `for...of` loop means cases execute one at a time, and all queries are SELECT-only, so there is no state modification between cases. The sandbox DB is effectively read-only throughout the eval run, making test isolation automatic. `resetSandbox` is called only at the end (via `closeAllSandboxes`) or when explicitly requested by case-specific reset logic.

**For production:** Any eval case that modifies the database should call `resetSandbox` after execution to restore the DB to its seed state. This ensures each case starts from a clean slate regardless of prior cases' behavior.
