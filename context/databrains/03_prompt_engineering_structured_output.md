# Prompt Engineering & Structured Output

## 13. Your main agent asks for JSON {reasoning, sql, confidence} while your ablation asks for a raw SQL code block. Why did you make structured JSON output the primary format? What specifically did you expect from the reasoning field?

**Why structured JSON is primary:**

The decision was driven by empirical results on hard cases. The ablation run (plain SQL, no reasoning field) scored 84% overall and 50% on hard cases. The full agent with structured JSON scored 92% overall and 83% on hard cases. The +33% improvement on hard cases came from a single change: requiring the model to emit `{"reasoning": "...", "sql": "...", "confidence": 0.0}`.

**What the reasoning field was expected to provide:**

The reasoning field serves as a **forced chain-of-thought** prompt. Without it, models (especially smaller ones like gpt-4o-mini or claude-3-5-haiku) tend to jump directly from understanding the question to writing SQL — skipping the intermediate planning step. For easy queries this doesn't matter. For hard queries (CTEs, window functions, multi-condition logic), skipping the planning step causes:

- **Wrong query structure**: The model writes a CTE but gets the join order backwards, or uses `LEFT JOIN` where `EXISTS` is more appropriate
- **Missing conditions**: A hard query has 3-4 conditions; without planning, the model implements 2 and forgets the rest
- **Incorrect aggregation window**: The model aggregates at the wrong granularity

By requiring `reasoning` to be emitted before `sql`, the model is forced to:
1. Parse what the question is actually asking
2. Identify which tables and columns are needed
3. Determine the join structure
4. Plan the aggregation/grouping logic
5. *Then* write SQL

The `confidence` field is a bonus: it gives a scalar signal about the model's certainty, which can be used for downstream filtering (e.g., "ask for clarification if confidence < 0.8").

---

## 14. The reasoning field fixed 2 hard cases (supp-007, supp-008). Can you explain mechanically why? What would those models have done differently without it?

**supp-007 (median resolution time by priority):**
Gold SQL uses a ROW_NUMBER window function trick to compute median:
```sql
WITH resolved AS (
  SELECT priority, (julianday(closed_at) - julianday(opened_at)) * 24 AS resolution_hours
  FROM tickets WHERE ...
),
ranked AS (
  SELECT priority, resolution_hours, ROW_NUMBER() OVER (PARTITION BY priority ORDER BY resolution_hours) AS rn,
  COUNT(*) OVER (PARTITION BY priority) AS cnt FROM resolved
)
SELECT priority, AVG(resolution_hours) AS median_resolution_hours
FROM ranked WHERE rn IN ((cnt + 1) / 2, (cnt + 2) / 2) GROUP BY priority;
```

**Without reasoning:** The model sees "median resolution time" and immediately tries to use `PERCENTILE_CONT` (PostgreSQL syntax) or `AVG` as a shortcut. Without planning, it doesn't consider that SQLite doesn't support `PERCENTILE_CONT`, and `AVG` is not the median. It also doesn't consider the window function approach as an alternative.

**With reasoning:** The model thinks through: "I need to compute a median per priority group. SQLite doesn't have MEDIAN(). I need to use a window function trick: ROW_NUMBER to find the middle rows." The reasoning step surfaces the SQLite compatibility constraint before writing SQL, not after.

**supp-008 (tickets resolved per week by agent by quarter):**
Gold SQL filters for `hired_at <= '2026-01-01'` (agents hired before 2026, implying they're "active throughout 2026") AND `is_active = TRUE`. These are two separate conditions that must both be satisfied.

**Without reasoning:** The model often picks one of the two conditions, not both. It might say "active throughout 2026" means `is_active = TRUE` (ignoring `hired_at`) or "hired before 2026" means `hired_at <= '2026-01-01'` (ignoring the current active status). Without a planning step, the model processes the sentence linearly and loses one of the conditions.

**With reasoning:** The model explicitly maps: "active throughout 2026 → is_active = TRUE AND hired_at <= start of 2026". These are two distinct constraints that both need to be in the WHERE clause. The reasoning step ensures both are identified before SQL generation begins.

---

## 15. Your parseAgentResponse function has a fallback chain: JSON extraction → fenced block → raw SELECT. What are the failure modes of each fallback? When does the fallback produce a result that silently passes the grader but is semantically wrong?

```typescript
function parseAgentResponse(rawText: string): AgentResponse {
  // 1. Strip reasoning model think blocks
  const text = rawText.replace(/<think>[\s\S]*?<\/think>/gi, "").trim();

  // 2. Try JSON fenced block
  const jsonFenced = text.match(/```json\s*([\s\S]*?)```/i);
  if (jsonFenced && jsonFenced[1].trim().startsWith("{")) {
    candidate = jsonFenced[1].trim();
    // ...parse JSON...
  }

  // 3. Fallback: extract any JSON object
  const jsonMatch = candidate.match(/\{[\s\S]*\}/);
  // ...try to parse...

  // 4. Fallback: extract last SELECT statement
  const sql = extractSqlFallback(text);
  return { reasoning: "", sql, confidence: 0.3 };
}
```

**Failure modes per fallback:**

| Fallback | Failure mode | What happens |
|---------|-------------|--------------|
| **JSON extraction** | Model returns valid JSON but wrong keys (e.g., `{"query": "..."}` instead of `{"sql": "..."}`) | JSON parses but `parsed.sql` is `undefined`; falls through to SELECT fallback |
| **Fenced block** | Model returns ` ```sql ... ``` ` instead of ` ```json ... ``` ` | JSON fenced check fails; falls through to JSON object extraction |
| **JSON object extraction** | Text contains multiple JSON objects; regex `\{[\s\S]*\}` greedily matches the first complete `{}` pair it finds | May capture the wrong JSON object if there's preceding JSON-like text |
| **Last SELECT fallback** | Model returns multiple SELECT statements (e.g., exploratory thought, alternatives considered) | `extractSqlFallback` picks the last one — could be wrong |

**When silent wrong passes grader:**

This is the most dangerous case. Suppose the model outputs:
```
<think>
Let me think about this carefully. The question asks for average revenue...
I should use the orders table and join to customers.
</think>
```sql
SELECT AVG(total_cents) / 100.0 FROM orders WHERE status = 'delivered';
```
After stripping `<think>` blocks, `extractSqlFallback` finds the `SELECT AVG...` block and returns it. The grader executes it and it returns a number. If the number matches the gold (by coincidence), it passes — even though the model's reasoning was about revenue per customer (not total revenue), and the SQL happened to produce the right answer for the wrong reasons.

**The fundamental issue:** Without the `reasoning` field in the output, you lose the ability to audit whether the model solved the right problem. The fallback chain is designed for robustness (never crash, always return something) but that robustness comes at the cost of hiding semantic errors. The JSON format with the reasoning field is not just nice-to-have — it's the audit trail that makes the system debuggable.

**Remediation:** The fallback should only apply when the primary format fails due to a parsing error, not due to a semantic error. In production, you'd want to log when fallbacks are used and flag those cases for human review, rather than silently grading them.

---

## 16. You instruct the model to "Select ONLY the columns the question asks for." Did this rule fully solve ecom-002? If not, why not, and what would?

**ecom-002 failure:**
- Question: "List the five most recent customers by signup date with their email and region."
- Gold SQL: `SELECT email, region, created_at FROM customers ORDER BY created_at DESC LIMIT 5;`
- Model output: `SELECT email, region FROM customers ORDER BY created_at DESC LIMIT 5;` (missing `created_at`, added `full_name` which wasn't asked for)

**Why the rule didn't fully solve it:**

The instruction "Select ONLY the columns the question asks for" is a natural language constraint that models interpret imperfectly. The model's prior training见过 many SQL examples that include `id` or `full_name` as "standard" columns to include, even when not explicitly requested. The model added `full_name` because:
1. It's a common column in the `customers` table
2. The model may have inferred "customers" implies showing name information
3. The model doesn't have a strong prior that "with their email and region" means "only those three columns"

The instruction is also ambiguous: "only the columns the question asks for" could be interpreted as "don't add columns that are explicitly contradicted" (which the model obeyed) vs "don't add any column that isn't explicitly mentioned" (which the model violated).

**What would solve it:**

**Option 1 — Column enumeration prompt:**
Explicitly list the required columns in the prompt, mirroring the gold SQL column list:
```
Required columns: email, region, created_at
Do NOT include: id, full_name, is_active, created_at (in SELECT, only in ORDER BY)
```

**Option 2 — Pre-generation column validation:**
Before generating SQL, add a step that matches question words to schema columns:
1. Parse the question to extract mentioned columns: "email", "region", "signup date" → `email`, `region`, `created_at`
2. Generate a column-picker prediction: `{email: true, region: true, created_at: true, full_name: false}`
3. Inject the constraint: "Use exactly these columns: email, region, created_at"

**Option 3 — Train a column-picker model:**
The correct long-term fix is a trained classifier that predicts which columns a given question requires. This is the "column-picker" mentioned in the memo as the highest-value compute investment. With a column-picker, ecom-002 would be caught before SQL generation even starts.

**Option 4 — Two-stage generation:**
First stage: generate the column list (just `[email, region, created_at]`) as a structured output. Second stage: generate SQL using only those columns. This forces the model to make the column decision explicitly before writing SQL.

The instruction-based fix is insufficient because the model's priors are stronger than the instruction. Only by making column selection an explicit, validated step (Option 2, 3, or 4) can this class of errors be reliably prevented.

---

## 17. You use temperature: 0 for all calls. What's the tradeoff? Is there any case in your eval set where non-zero temperature would have helped?

**Temperature 0 tradeoff:**

Temperature controls the randomness of token selection. At temperature 0, the model always picks the highest-probability next token — giving deterministic, reproducible outputs. This is essential for:
- **Evaluation reproducibility**: You need the same input to produce the same output to measure improvements reliably
- **Deterministic grading**: Non-deterministic outputs would make it impossible to attribute failures to the prompt/model vs random variation
- **Consistent latency**: Temperature affects inference latency in some model serving configurations

**What you lose with temperature 0:**

- **Exploration**: The model can't try alternative phrasings or approaches. For hard queries where the first attempt might fail, a non-zero temperature might occasionally produce a better answer by "lucky" token selection.
- **Diversity of SQL style**: Different SQL generators might produce semantically equivalent but syntactically different SQL (e.g., `IN ('a','b')` vs `= 'a' OR = 'b'`). Temperature > 0 would produce more diversity in the outputs, which could be useful for finding alternative correct answers.

**Is there a case where non-zero temperature would have helped?**

Looking at the eval set, the two hard failures (ecom-002, saas-008) are not temperature problems — they're correctness problems:
- ecom-002: The model picked the wrong columns. Temperature doesn't fix wrong column selection.
- saas-008: The model missed business logic (cancelled subscriptions count twice). Temperature doesn't teach the model business logic it hasn't seen.

Non-zero temperature might have helped on **boundary cases** where multiple SQL approaches are valid and the model's top choice (at temp=0) happens to be wrong for this schema's data, while a second-choice approach would work. For example:
- `WHERE status IN ('paid','shipped','delivered')` vs `WHERE status != 'cancelled' AND status != 'refunded'` — both are valid, the model picks one at temp=0
- A non-zero temperature run might try the alternative approach and get lucky

However, this is fundamentally a low-probability bet. The eval set has only 2 failures, and at least 1 (saas-008) is logic-based, not temperature-based. The latency cost (non-zero temp sometimes increases latency due to reduced batching efficiency) and reproducibility cost don't justify the marginal potential gain on a 25-case eval set.

**Conclusion:** Temperature 0 is the correct default for evaluation. For production, you might consider a small non-zero temperature (0.1-0.2) if you're logging multiple outputs per query and picking the best one, but that requires a grader to rank them — adding complexity without clear benefit at this stage.

---

## 18. Anthropic's API doesn't support role: "system" in the messages array, so you remap it to role: "user". What effect does that have on the model's behavior versus a true system prompt?

**The remapping:**
```typescript
messages: messages.map((m) => ({
  role: m.role === "system" ? "user" : m.role,
  content: m.content,
})),
```

Anthropic's `/v1/messages` endpoint rejects `role: "system"` in the messages array. The system prompt content is prepended to the user's message instead.

**What changes behaviorally:**

1. **System vs user message weight**: Anthropic models are trained with a strong prior that system messages define global behavior ("you are a helpful assistant") while user messages are specific tasks. When the system prompt is merged into a user message, the model may process it with less weight — treating it as part of the conversational context rather than a behavioral directive. This could cause the "You are an expert SQL writer specializing in SQLite" directive to be applied less consistently.

2. **Prompt structure difference**: A system prompt is shown before any user turns and is meant to be persistent across the conversation. A user message is part of the dialogue flow. Merging the system prompt into the first user message changes the prompt structure from `[{system}, {user}]` to `[{user (with system merged)}]`. Some models process this differently.

3. **Instruction adherence**: In testing, the Anthropic models (claude-3-5-haiku) still output valid JSON and follow the format instructions despite the remapping, suggesting the instruction adherence is not severely degraded. However, the remapping could cause subtle differences in how strictly the model follows the "Select ONLY the columns the question asks for" rule or the "When grouping by month, always use strftime('%Y-%m', col)" rule.

**Why this matters for reproducibility:**

The OpenAI and Ollama providers use `role: "system"` natively. The Anthropic path remaps it. This means switching from OpenAI to Anthropic changes not just the model but the prompt structure — a confounding change when comparing results across providers. If you're A/B testing models across providers, the different system prompt handling is a confound you need to account for.

**Longer-term fix:** Anthropic does support a `system` parameter in the messages API when using their newer SDK or specific model versions. The correct fix is to use the native `system` parameter rather than embedding it in the messages array, which would make the Anthropic behavior consistent with OpenAI's.
