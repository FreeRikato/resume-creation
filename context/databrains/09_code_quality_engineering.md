# Code Quality & Engineering

## 51. You have two parallel call stacks: callLLM / callLLMPlain and repairSql / repairSqlPlain. What refactoring would you do if you had another hour?

**The duplication pattern:**

The codebase has parallel stacks that differ only in output format handling:

```
agentFn → buildPrompt → callLLM → parseAgentResponse → repairSql → callLLM → parseAgentResponse
ablationFn → buildPromptPlain → callLLMPlain → extractSqlFallback → repairSqlPlain → callLLMPlain → extractSqlFallback
```

**Priority refactoring: Extract format configuration as a parameter**

```typescript
type OutputFormat = "json" | "plain_sql";

type AgentCallConfig = {
  buildPrompt: (
    schemaId: SchemaId,
    schemaDdl: string,
    question: string,
    fewShots: FewShotExample[]
  ) => ChatMessage[];
  callLLM: (messages: ChatMessage[]) => Promise<LlmCallResult>;
  parseResponse: (raw: string) => { sql: string; confidence: number; reasoning: string };
  repairInstruction: string;
};

const JSON_CONFIG: AgentCallConfig = {
  buildPrompt,
  callLLM,
  parseResponse: parseAgentResponse,
  repairInstruction: 'Fix and return valid JSON: {"reasoning": "...", "sql": "...", "confidence": 0.0}',
};

const PLAIN_CONFIG: AgentCallConfig = {
  buildPrompt: buildPromptPlain,
  callLLM: callLLMPlain,
  parseResponse: (raw) => ({ sql: extractSqlFallback(raw) ?? "", confidence: 0.5, reasoning: "" }),
  repairInstruction: 'Fix and respond with a fenced SQL block:\n```sql\nSELECT ...;\n```',
};

async function runAgent(c: EvalCase, config: AgentCallConfig): Promise<AgentCaseResult> {
  const schemaDdl = loadSchema(c.schema_id);
  const fewShots = selectFewShots(c.question, c.schema_id, 2);
  const messages = config.buildPrompt(c.schema_id, schemaDdl, c.question, fewShots);
  
  const llmResult = await config.callLLM(messages);
  const parsed = config.parseResponse(llmResult.rawResponse);
  
  // repair logic using config.repairInstruction
  const repairResult = await repairSql(parsed.sql, c.schema_id, messages, config);
  
  return { generated_sql: repairResult.sql, ... };
}
```

Then `agentFn = (c) => runAgent(c, JSON_CONFIG)` and `ablationFn = (c) => runAgent(c, PLAIN_CONFIG)`.

This eliminates the `callLLM/callLLMPlain` split, the `repairSql/repairSqlPlain` split, and the `buildPrompt/buildPromptPlain` split simultaneously — replacing them with a single configurable runner.

**Priority 2 — Repair as a higher-order function:**

```typescript
async function withRepair(
  sql: string,
  schemaId: SchemaId,
  originalMessages: ChatMessage[],
  callFn: (messages: ChatMessage[]) => Promise<{ sql: string }>,
  formatInstruction: string,
): Promise<RepairResult> {
  const db = getSandboxDb(schemaId);
  try {
    db.prepare(sql).all();
    return { sql, repaired: false, ...zero };
  } catch (err) {
    const repairMessages: ChatMessage[] = [
      ...originalMessages,
      { role: "assistant", content: sql },
      { role: "user", content: `That SQL failed: ${err}\n\nFix: ${formatInstruction}` },
    ];
    try {
      const result = await callFn(repairMessages);
      return { sql: result.sql, repaired: true, ... };
    } catch {
      return { sql, repaired: false, ...zero };
    }
  }
}
```

Then `repairSql` becomes `withRepair(sql, schemaId, messages, callLLM, 'JSON format')` and `repairSqlPlain` becomes `withRepair(sql, schemaId, messages, callLLMPlain, 'fenced SQL block')`.

---

## 52. getSandboxDb is a module-level singleton registry. What are the implications for running the eval suite in parallel processes? How would you make it thread-safe or process-safe?

**Current implementation:**

```typescript
const registry: Registry = {
  ecommerce: undefined,
  saas_billing: undefined,
  support_tickets: undefined,
};

export function getSandboxDb(schemaId: SchemaId): DB {
  if (registry[schemaId]) return registry[schemaId];
  const db = new Database(":memory:");
  db.exec(loadSchema(schemaId));
  seed[schemaId](db);
  registry[schemaId] = db;
  return db;
}
```

**Implications for concurrent execution:**

**Within a single Node.js process:**
Node.js is single-threaded, so concurrent eval cases would use `Promise.all` or similar concurrency primitives. With the current code:
1. **Race on initialization**: Two concurrent `getSandboxDb("ecommerce")` calls both see `undefined`, both create a new DB, both try to store. The second write wins in the registry, but the first caller's reference points to an orphaned DB instance.
2. **State divergence**: The orphaned DB instance might have been seeded partially before the second caller's seed overwrote it. You now have two DB instances with potentially different states.
3. **better-sqlite3 is synchronous**: `db.prepare(sql).all()` blocks the event loop. Concurrent calls serialize, but worse — if one call's transaction isn't committed before another reads, you get inconsistent reads.

**Across multiple Node.js processes:**
Each process has its own copy of the module. Two `run-eval.ts` processes each have their own `registry`. No shared state — but also no coordination. If both try to run `resetSandbox`, only the second process's call matters (each process's DB is independent).

**Thread/process-safe design:**

**Option A — Process-per-case (simplest for eval):**
Spawn a child process per eval case. Each process has its own isolated DB. IPC overhead is high (~100ms per case) but correctness is guaranteed.

**Option B — Mutex-protected singleton with per-process registry:**
```typescript
import { Mutex } from "async-mutex";

const registry: Registry = { /* ... */ };
const initMutex = new Mutex();

export async function getSandboxDb(schemaId: SchemaId): Promise<DB> {
  if (registry[schemaId]) return registry[schemaId];
  
  await initMutex.acquire();
  try {
    // Double-check after acquiring lock
    if (registry[schemaId]) return registry[schemaId];
    const db = new Database(":memory:");
    db.exec(loadSchema(schemaId));
    seed[schemaId](db);
    registry[schemaId] = db;
    return db;
  } finally {
    initMutex.release();
  }
}
```

Note: `better-sqlite3` is synchronous, so the mutex only protects initialization. Concurrent reads/writes within a single DB are serialized by SQLite's own locking.

**Option C — Factory pattern with explicit lifecycle:**
Replace the module-level singleton with an explicit `EvalRunner` class:

```typescript
class EvalRunner {
  private sandboxes: Registry = { /* undefined */ };
  
  getSandbox(schemaId: SchemaId): DB { /* ... */ }
  resetSandbox(schemaId: SchemaId): DB { /* ... */ }
  closeAll(): void { /* ... */ }
}

// In run-eval.ts:
const runner = new EvalRunner();
for (const c of cases) {
  await runOneCase(c, runner);
}
runner.closeAll();
```

This makes the sandbox lifecycle explicit and prevents accidental cross-run contamination.

---

## 53. Your parseAgentResponse strips <think> blocks from reasoning models. Why is that necessary? What happens if you don't strip them?

```typescript
const text = rawText.replace(/<think>[\s\S]*?<\/think>/gi, "").trim();
```

**Why stripping is necessary:**

Reasoning models (MiniMax-M2.7 specifically, but also Claude with extended thinking) emit their internal chain-of-thought as XML-like tokens (`<think>...` ... `</thinking>`) before the final output. These are not meant to be seen by the end user or processed by downstream code — they're model internals.

**What happens if you don't strip them:**

1. **JSON parse breaks**: The raw response is `<think>...model thinking...</thinking>{"reasoning": "...", "sql": "..."}`. The JSON regex `\{[\s\S]*\}` would match the first `{` it finds — potentially inside the `<think>` block — producing a malformed or incomplete JSON object that fails to parse.

2. **ExtractSqlFallback returns wrong SQL**: If the model's thinking contains SQL-like text (e.g., `"I should write SELECT * FROM..."`), `extractSqlFallback` using the last SELECT statement might return text from the thinking block instead of the actual final query.

3. **Telemetry noise**: The `raw_response` stored for debugging would contain 500-2000 tokens of thinking text per response, making log analysis harder.

**What happens in the ablation path without stripping:**

The ablation doesn't use `parseAgentResponse` — it uses `extractSqlFallback` directly on the raw text. If the raw text contains a `<think>` block with SQL-like content, `extractSqlFallback` picks the last `SELECT...;` in the text. If the thinking block has SQL in it (which it often does for reasoning models), the last SELECT might be from the thinking block, not the actual final answer. This is a silent error — the ablation might grade the model's thinking-outloud SQL rather than its actual answer.

**The stripping is critical for:**

1. **Correct JSON parsing**: Ensures the JSON regex finds the actual JSON output, not something in the thinking block
2. **Correct SQL extraction in ablation**: Ensures `extractSqlFallback` returns the final SQL, not intermediate thinking
3. **Reproducibility**: Without stripping, the same input could produce different outputs depending on how the thinking block happened to be formatted

---

## 54. The extractSqlFallback function picks the last SELECT statement in the response. Why last rather than first? Can you construct a model response where this gives the wrong query?

```typescript
const all = [...text.matchAll(/\bSELECT\b[\s\S]*?;/gi)];
if (all.length) return all.at(-1)![0].trim();
```

**Why last instead of first:**

Models that produce SQL often go through a reasoning process. They might:
1. Explain their approach (`<think>: I'll write a query that...`)
2. Write an initial query that they then realize is wrong
3. Revise it to a corrected version

The last `SELECT...;` is most likely to be the final, refined answer — the one the model actually intends to return. The first SELECT might be an abandoned intermediate attempt.

**Constructing a case where "last SELECT" is wrong:**

Consider a model response like:

```
<think>
The user wants the top 5 customers by revenue. Let me think about this:
1. Join customers to orders
2. Sum up total_cents by customer
3. Order by sum and limit to 5

Let me write that query:
</think>

Here's the SQL to get total revenue by customer:

```sql
SELECT c.email, SUM(o.total_cents) / 100.0 AS revenue_dollars
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.email
ORDER BY revenue_dollars DESC
LIMIT 5;
```

Wait, I need to filter for revenue-eligible orders only (paid, shipped, delivered):

```sql
SELECT c.email, SUM(o.total_cents) / 100.0 AS revenue_dollars
FROM customers c
JOIN orders o ON o.customer_id = c.id
WHERE o.status IN ('paid', 'shipped', 'delivered')
GROUP BY c.id, c.email
ORDER BY revenue_dollars DESC
LIMIT 5;
```

**Problem:** The first query (without the status filter) is the wrong one. The second query (with the filter) is the correct one. The model correctly identifies the need for the filter and revises the query. The last SELECT is the corrected, correct query.

**A case where "last SELECT" gives the WRONG query:**

If the model makes an error in revision:

```
<think>
Let me query total revenue. I need to join orders and customers and sum total_cents.
</think>

```sql
SELECT c.email, SUM(o.total_cents) / 100.0 AS revenue_dollars
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.email
ORDER BY revenue_dollars DESC
LIMIT 5;
```

Actually, the revenue column is `total_cents` on the orders table, not joined:

```sql
SELECT c.email, SUM(total_cents) / 100.0 AS revenue_dollars
FROM customers c
JOIN orders o ON o.customer_id = c.id
GROUP BY c.id, c.email
ORDER BY revenue_dollars DESC
LIMIT 5;
```

Now the query is broken — it references `total_cents` ambiguously (both tables have it). The last SELECT is syntactically broken SQL. The first SELECT was actually more correct.

**Mitigation:** The grader catches this because the broken SQL throws in the sandbox. But if both queries were syntactically valid but semantically different, "last SELECT" could silently return the wrong one. A safer approach would be to pick the first `SELECT...;` after the last `</think>` or `</thinking>` block, which would skip all thinking-block SQL and only consider post-reasoning SQL.

---

## 55. You use better-sqlite3 for the sandbox. Why synchronous SQLite rather than an async driver? What would change if you needed to run the grader against a real PostgreSQL instance?

**Why synchronous better-sqlite3:**

1. **Simplicity**: better-sqlite3 is a synchronous library, meaning each SQL operation blocks until completion. The call stack is linear: you call `db.prepare(sql).all()` and you get results immediately. No callbacks, no Promises, no async/await ceremony.

2. **No event loop blocking concern for eval**: The eval suite is not a web server handling concurrent requests. It's a sequential batch job that executes one query at a time against an in-memory database. There's no concurrency to manage, so async doesn't provide benefit.

3. **Performance for single-threaded workloads**: In a single-threaded sequential workload, synchronous calls have slightly lower overhead than async (no Promise construction, no microtask queue). For 25 eval cases with sub-10ms queries, this is negligible, but for a larger eval suite it adds up.

4. **Simpler transaction management**: With synchronous calls, transactions are straightforward:
```typescript
const db = getSandboxDb(schemaId);
const transaction = db.transaction(() => {
  db.prepare(sql1).all();
  db.prepare(sql2).all();
});
transaction();
```
This is much simpler than async transaction patterns.

**What would change for PostgreSQL:**

1. **Driver change**: Replace `better-sqlite3` with `pg` (async PostgreSQL driver). All query calls become async.

2. **Dialect differences**: SQLite and PostgreSQL have different SQL dialects. The code already handles this in limited ways (e.g., the prompt tells the model "use SQLite"). For PostgreSQL grading:
   - `strftime('%Y-%m', col)` → `TO_CHAR(col, 'YYYY-MM')` or `DATE_TRUNC('month', col)`
   - `julianday()` → `EXTRACT(EPOCH FROM (end - start)) / 86400`
   - `CURRENT_TIMESTAMP` → `NOW()`
   - `ROW_NUMBER()` OVER → works in both

3. **Connection pooling**: PostgreSQL requires connection management. You'd need a pool:
```typescript
import { Pool } from "pg";
const pool = new Pool({ max: 10 });
const db = await pool.connect();
```

4. **Grader API change**:
```typescript
// Current (synchronous)
const db = getSandboxDb(schemaId);
const rows = db.prepare(sql).all();

// For PostgreSQL (async)
const db = await getPgPool(schemaId);
const { rows } = await db.query(sql);
```

5. **Transaction isolation**: SQLite's default isolation is fine for read-only eval. PostgreSQL's default (READ COMMITTED) might cause issues with concurrent test runs if you parallelize.

**The practical answer:** The synchronous SQLite driver is the right choice for this eval harness. Switching to PostgreSQL would require significant refactoring (all query calls become async, connection pooling, dialect translation), and the benefit (testing against production-like DB) doesn't outweigh the complexity for an eval harness.

---

## 56. Your run-eval.ts uses a sequential for...of loop over eval cases. What would concurrent execution look like? What are the risks?

**Current sequential execution:**

```typescript
for (const c of cases) {
  const result = await agentFn(c);  // one at a time
  // grade and record
}
```

**What concurrent execution would look like:**

```typescript
const results = await Promise.all(
  cases.map(c => agentFn(c))  // all at once
);
```

Or with controlled concurrency (batch of 5):

```typescript
async function batched<T>(items: T[], fn: (item: T) => Promise, batchSize = 5): Promise<T[]> {
  const results: T[] = [];
  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize);
    results.push(...await Promise.all(batch.map(fn)));
  }
  return results;
}
```

**Risks of concurrent execution:**

1. **Sandbox DB state corruption** (most critical):
   - Two concurrent cases both read/write the same SQLite in-memory DB
   - If one case modifies data (INSERT/UPDATE — though current eval is SELECT-only), another case sees inconsistent state
   - Even with SELECT-only, SQLite's concurrent read performance degrades with many simultaneous connections

2. **API rate limiting**:
   - `Promise.all(cases.map(agentFn))` fires 25 concurrent LLM calls
   - Most providers (OpenAI, Anthropic) have per-second rate limits
   - OpenAI: ~60-120 requests/minute for most accounts
   - Anthropic: ~50 requests/minute
   - 25 concurrent calls would likely hit rate limits immediately

3. **Resource exhaustion**:
   - Each `agentFn` holds memory for the prompt, response, and result
   - 25 concurrent LLM calls = 25 in-flight HTTP requests = ~50-100MB of memory
   - On a memory-constrained machine, this could OOM

4. **Logging confusion**:
   - Console.log statements from concurrent cases interleave
   - `console.log([${c.id}] ...)` output becomes garbled
   - Harder to trace which case is which during debugging

5. **Latency predictability**:
   - With sequential execution, latency is deterministic: sum of all case latencies
   - With concurrent, you get thundering herd on API endpoints and non-deterministic ordering of results

**How to mitigate:**

1. **Controlled concurrency**: Process cases in batches of 3-5 with `Promise.all` within each batch
2. **Per-case sandbox isolation**: Each case gets its own in-memory DB instance (requires fixing the singleton issue first)
3. **Token bucket rate limiting**: Use a rate limiter (e.g., `bottleneck` npm package) to ensure max N concurrent calls
4. **Structured logging**: Use a logger that prefixes each line with case ID and is thread-safe

**The honest answer:** Concurrent execution would speed up the eval (25 cases in ~3-5 minutes vs ~15 minutes sequential), but introduces rate limiting, memory, and sandbox isolation issues. For an eval suite that runs 2-3 times per development session, sequential is fine. For a production test harness running hundreds of cases nightly, concurrent with proper rate limiting would be worth the complexity.
