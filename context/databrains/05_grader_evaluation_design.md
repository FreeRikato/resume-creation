# Grader & Evaluation Design

## 25. Why did you choose result-set equivalence over exact-string SQL matching? Give a concrete example from your eval set where two syntactically different queries produce the same result.

**Why result-set equivalence:**

Exact string matching is brittle — it fails any correct query that differs in:
- Whitespace, newlines, indentation
- Column alias names (`revenue_dollars` vs `total_revenue_dollars`)
- Column order (if ORDER BY is absent)
- Function forms (`COUNT(*)` vs `COUNT(1)`)

The goal is to verify the model answered the question correctly, not that it generated a specific SQL string. Result-set equivalence (same rows and values, regardless of column names or order) is the right semantic equivalence test.

**Concrete example from the eval set:**

**ecom-004** — "What is total revenue in dollars for Q1 2026?"

**Gold SQL:**
```sql
SELECT SUM(total_cents) / 100.0 AS revenue_dollars
FROM orders
WHERE status IN ('paid', 'shipped', 'delivered')
  AND placed_at >= '2026-01-01' AND placed_at < '2026-04-01';
```

**Model's SQL (passed):**
```sql
SELECT SUM(total_cents) / 100.0 AS total_revenue_dollars
FROM orders
WHERE status IN ('paid', 'shipped', 'delivered')
  AND placed_at >= '2026-01-01' AND placed_at < '2026-04-01';
```

Differences:
- Alias: `revenue_dollars` vs `total_revenue_dollars`
- Order: Gold has the WHERE clause with status before date; model has status after date

These are syntactically different but semantically equivalent. Both return the same single numeric value. Result-set equivalence passes both. Exact string matching would fail the model.

**Another example — supp-004:**
```sql
-- Gold:
WHERE (t.first_response_at IS NOT NULL AND ... ) OR (t.first_response_at IS NULL AND ...)

-- Model:
WHERE (...same logic but written with a CASE expression inside the OR)
```

Same logic, different SQL structure, same result set. Result-set equivalence correctly passes both.

---

## 26. Your normalizeValue function rounds floats to 4 decimal places and lowercases strings. Walk me through a case where this normalization could cause a false positive (a pass when the results are actually different).

```typescript
function normalizeValue(val: unknown): unknown {
  if (val === null || val === undefined) return "NULL";
  if (val instanceof Date) return val.toISOString().slice(0, 10);
  if (typeof val === "number" && !Number.isInteger(val)) {
    return Number(val.toFixed(4));  // rounds to 4 decimal places
  }
  return String(val).toLowerCase().trim();
}
```

**False positive scenario — floating point precision loss:**

The `toFixed(4)` rounding means values that differ only beyond the 4th decimal place are considered equal.

**Example:**
- Gold query: `SELECT AVG(price_cents) FROM orders` → result: `42.123456789`
- Model query: `SELECT SUM(price_cents) / COUNT(*) FROM orders` → result: `42.123456789`

Both round to `42.1235` at 4 decimal places → grader passes.

**But what if the model has a subtle bug?**
- Gold: `SELECT AVG(total_cents) / 100.0 FROM orders WHERE status = 'delivered'` → `73.2156`
- Model: `SELECT AVG(total_cents) / 100.0 FROM orders WHERE status = 'paid'` (missed the delivered filter, but accidentally got the same average because of data distribution) → `73.2157`

The values differ at the 4th decimal place (73.2156 vs 73.2157), but both round to `73.2156` after `toFixed(4)`, so the grader passes — a false positive.

**Another scenario — string normalization collision:**
- Gold returns: `{"region": "us-east"}`
- Model returns: `{"region": "US-EAST"}`
- Normalization lowercases both → passes as equal

But if the business logic cares about case sensitivity (e.g., "US-East" is a different region from "us-east"), the grader is silently accepting a wrong result. In this eval set, regions are consistently lowercase in the seed data, so this isn't a practical issue, but in production with real data, case normalization could mask real bugs.

**The fundamental issue:** Normalization is a lossy transformation. Any lossy comparison can introduce false positives. The grader's normalization is acceptable for the eval set's small integer and string data, but for financial or scientific queries where precision matters beyond 4 decimal places, the normalization threshold would need to be configurable.

---

## 27. Your grader strips column names entirely — it only compares values. What class of bugs does this hide? When would this matter in production but not in your eval?

**What column-stripping hides:**

The grader converts each row to `JSON.stringify(Object.values(row))` — column names are discarded. This means:

1. **Wrong column that happens to have the same value**: If the model returns `SELECT full_name FROM customers` instead of `SELECT email FROM customers`, both queries return strings. If the model's wrong column contains the same values as the correct column (e.g., `full_name` = "alice@example.com" and `email` = "alice@example.com" by coincidence in the seed data), the grader passes.

2. **Mismatched column count with coincidental value overlap**: The grader checks column count before comparison, so this is partially protected. But if `COUNT(*)` returns `5` and `COUNT(column)` returns `5`, the grader can't distinguish them unless the column count check catches it.

3. **Transposed columns**: If the gold returns `SELECT region, email` and the model returns `SELECT email, region`, after `Object.values()` both become `["us-east", "alice@example.com"]` — the grader treats them as equal even though the column order is swapped. The column count check provides some protection, but if both queries return 2 columns with the same values in different positions, the grader passes.

**When this matters in production but not in eval:**

**In eval:** The seed data has controlled, unique values per column. In `customers`, `email` is unique and `region` is one of 4 values. The grader's column-stripping doesn't cause false positives because the seed data is well-designed.

**In production:** Real tenant data has:
- Columns with duplicate or near-duplicate values across rows
- Columns where the same underlying value appears in multiple columns (e.g., `shipping_region` and `billing_region` might coincidentally match for many customers)
- Columns where the model picks the wrong aggregation that coincidentally produces the same aggregate value (e.g., `AVG(price)` and `AVG(price * 0.9)` could produce numerically similar but semantically different averages)

**Production fix:** The grader should compare column names AND values. A production-grade grader would:
1. Execute both queries and capture the column names
2. Compare column names with normalization (case-insensitive, trimmed)
3. Compare values with tolerance for floats
4. If column names differ, flag as a potential wrong-column selection (even if values match)

This would catch ecom-002 (model picked `full_name` instead of `created_at`) in production.

---

## 28. The sortRows function sorts by serialized values to handle unordered result sets. What happens if two rows have the same values in different columns? Is this a real edge case in your eval set?

```typescript
function sortRows(rows: QueryResult[]): Record<string, unknown>[] {
  const normalized_rows = rows.map(normalizeRow);
  const sorted_rows = normalized_rows.sort((a, b) =>
    serializeRow(a).localeCompare(serializeRow(b)),
  );
  return sorted_rows;
}

function serializeRow(row: Record<string, unknown>): string {
  return JSON.stringify(Object.values(row));
}
```

**Edge case analysis:**

If two rows have the same values in different columns, `Object.values()` returns the same array, so `JSON.stringify` produces the same string. The sort is stable, so the order of these rows relative to each other is arbitrary — but since they're identical after normalization, the grader correctly considers them equal.

**Example:**
- Row A: `{email: "alice@example.com", region: "us"}`
- Row B: `{region: "us", email: "alice@example.com"}`

After `normalizeRow`: Both produce `{email: "alice@example.com", region: "us"}` (keys sorted alphabetically). After `serializeRow`: Both produce `'["alice@example.com","us"]'`. They sort to the same position.

**A more problematic case — rows that are truly equal but come from different column combinations:**

Suppose the gold query returns `{count: 5}` and the model query returns `{total: 5}`. After normalization:
- Gold: `{count: "5"}` → `JSON.stringify(["5"]) = '["5"]'`
- Model: `{total: "5"}` → `JSON.stringify(["5"]) = '["5"]'`

The grader passes because values match — but the model returned the wrong column name. This is the column name stripping issue discussed above. In this eval set, single-value aggregate queries are common enough that this is a real risk.

**Is this a real edge case in the eval set?**

Yes — ecom-001 is `SELECT COUNT(*) AS active_products FROM products WHERE is_active = TRUE;` which returns a single row with one column. If the model returned `SELECT COUNT(*) AS cnt FROM products WHERE is_active = 1;`, the grader would pass it because both return `[[5]]` (one row, one value) after normalization. The alias difference (`active_products` vs `cnt`) doesn't matter because column names are stripped.

The eval set mitigates this by having the seed data designed such that wrong-column selections tend to produce wrong values (e.g., if you pick `full_name` instead of `email`, you get different strings). But for aggregate queries returning a single numeric value, the grader is essentially accepting any query that returns the right number.

---

## 29. You have a GOLD_SQL_ERROR path in the grader. When would the gold SQL itself fail? What does that tell you about your test data quality?

```typescript
try {
  goldRows = db.prepare(goldSql).all();
} catch (e) {
  return { passed: false, goldResult: [], predictedResult: [], error: `GOLD_SQL_ERROR: ${e}` };
}
```

**When gold SQL fails:**

1. **Schema drift**: The gold SQL references columns or tables that don't exist in the loaded schema. This happens if someone updates the schema file but forgets to update the gold SQL in `evalset.jsonl`, or vice versa.

2. **SQLite vs PostgreSQL syntax mismatch**: Gold SQL was written for a different database dialect. For example, `EXTRACT(YEAR FROM date_col)` is valid PostgreSQL but not SQLite. The current system uses SQLite for grading, so any PostgreSQL-specific syntax causes a gold SQL error.

3. **Typo in gold SQL**: A missing parenthesis, wrong table alias, or malformed query in the eval set. This is a test data authoring error.

4. **Schema file missing**: If `schemas/{schema_id}.sql` is missing or malformed, the DB can't be created and any gold SQL referencing it will fail.

**What this tells you about test data quality:**

A `GOLD_SQL_ERROR` is a test data quality failure, not an agent failure. In a healthy eval set, `GOLD_SQL_ERROR` count should be zero. Any occurrence signals:

- **Authoring errors**: Someone wrote gold SQL that doesn't actually work against the schema
- **Dialect assumptions**: The gold SQL was written for a different target database than the grader uses
- **Stale test data**: The schema evolved but the gold SQL wasn't updated to match

**In this eval set:** By inspection, all gold SQL uses SQLite-compatible syntax (strftime, julianday, etc.). The schema was designed specifically for SQLite. This suggests the eval set was carefully crafted. A `GOLD_SQL_ERROR` in this system would be a red flag — it means the eval set has a quality problem that could cause false negatives (cases that fail because the gold is wrong, not because the agent is wrong).

**Mitigation:** Run a schema validation pass before any eval run: for each case, execute the gold SQL against the sandbox and assert it doesn't throw. This catches gold SQL errors before they pollute the experiment results.

---

## 30. Your RunSummary breaks results down by difficulty (easy/medium/hard). How was difficulty defined for the eval set? Is it the right axis? What other breakdowns would give more signal?

**How difficulty was defined:**

The `difficulty` field in `evalset.jsonl` was assigned by the evaluator (the candidate or the evaluation designer) based on SQL pattern complexity:

| Difficulty | Criteria |
|------------|----------|
| **easy** | Single table, single condition, simple aggregate (COUNT, SUM), no joins |
| **medium** | JOINs, multi-condition WHERE, GROUP BY with aggregation, date range filtering |
| **hard** | CTEs, window functions, multi-step aggregation, complex business logic (MRR calculation), median computation |

**Is difficulty the right axis?**

Difficulty is a useful first-order axis but it's not the most diagnostic. A "hard" case can fail for many reasons:
- saas-008 (hard) failed because of missing business logic about cancelled subscriptions — this is NOT a SQL syntax problem, it's a domain knowledge problem
- supp-008 (hard) failed because of a row count mismatch — this is a logic structure problem, not a syntax problem

Knowing "this case is hard and it failed" doesn't tell you WHY it failed, which is what you'd need to fix it.

**More useful breakdowns:**

1. **By failure type** (syntax error vs semantic error vs wrong columns vs missing logic):
   ```
   failures: {
     syntax_errors: [...],
     semantic_errors: [...],  ← where SQL runs but result is wrong
     column_pick_errors: [...],  ← ecom-002 class
     missing_business_logic: [...],  ← saas-008 class
   }
   ```

2. **By SQL pattern** (aggregate only, join, CTE, window function, subquery):
   ```
   by_pattern: {
     simple_select: { total: 5, passed: 5 },
     group_by_agg: { total: 6, passed: 5 },
     cte: { total: 3, passed: 2 },
     window_fn: { total: 2, passed: 1 },
   }
   ```

3. **By schema domain knowledge required** (cents→dollars conversion, status filtering, NULL handling):
   ```
   by_schema_knowledge: {
     money_conversion: { total: 4, passed: 3 },  ← ecom-004 class
     status_filter: { total: 8, passed: 7 },
     null_handling: { total: 3, passed: 2 },
   }
   ```

4. **By confidence score bin** (if confidence is saved):
   ```
   confidence_bin_0_7: { total: 3, passed: 1 },
   confidence_bin_0_7_0_85: { total: 5, passed: 4 },
   confidence_bin_0_85_1_0: { total: 17, passed: 17 },
   ```

The confidence-vs-accuracy breakdown would be the most actionable for production deployment: if confidence < 0.85 and accuracy is only 30% at that confidence level, that's your "ask for clarification" threshold.

---

## 31. You ran three configurations: baseline, ablation (plain SQL), and full agent. Why not run more ablations — e.g., no repair loop, or no schema pruning? What would the ideal ablation matrix look like?

**What was run:**

| Config | Model | Pass Rate | Notes |
|--------|-------|-----------|-------|
| Baseline | MiniMax-M2.7 | 36% | No prompt engineering |
| Baseline | gpt-5.4-mini | 60% | Model swap only |
| Ablation (plain SQL) | gpt-5.4-mini | 84% | No structured output, no reasoning |
| Full agent | gpt-5.4-mini | 92% | + structured output, + reasoning |

**Why not more ablations?**

The three configurations were chosen to isolate the two biggest-effect changes:
1. **Model quality** (baseline gpt-5.4-mini vs baseline MiniMax-M2.7) — massive latency and accuracy difference
2. **Structured output** (ablation vs full agent) — the +8% that came from forcing reasoning

Running "no repair loop" or "no schema pruning" as separate ablations would have been informative but each run costs API credits and time. With only 25 cases, you need a large sample size to distinguish the effect of a small-change ablation from noise.

**Ideal ablation matrix:**

The full orthogonal matrix would be:

| Ablation | Variables Held Constant | Marginal Contribution |
|----------|------------------------|----------------------|
| No few-shot | structured output, repair loop | +4% (22→23/25) — marginal |
| No repair loop | structured output, few-shot | ? — unknown |
| No structured output | few-shot, repair loop | -8% (92→84%) — large |
| No reasoning field (but keep JSON) | few-shot, repair loop | ? — unknown |
| No schema pruning | few-shot, repair, structured output | 0 (pruning not implemented) |
| Temperature 0.5 | all same | ? — unknown |
| Different k for few-shot (k=1, k=3, k=5) | all same | ? — unknown |

**The most valuable missing ablations:**

1. **No repair loop** (vs ablation with repair): Would tell you whether the 15% repair trigger rate is worth the latency cost. Currently unknown.

2. **No reasoning field but JSON format** (vs full JSON): Would isolate whether the +8% from structured output comes from the JSON forcing the model to think (reasoning field) vs the JSON format itself. Currently confounded.

3. **Few-shot with k=1 vs k=3 vs k=5**: Would establish the optimal k. Currently k=2 was chosen by intuition, not measurement.

**The honest answer:** With 25 cases, the variance on each configuration's pass rate is ±8-10% (95% CI). You can't reliably distinguish between ablation effects smaller than ~15% with this sample size. The right approach is to grow the eval set to 100+ cases, then run the full orthogonal ablation matrix to find the highest-leverage improvements.
