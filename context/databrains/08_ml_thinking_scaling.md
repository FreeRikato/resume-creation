# ML Thinking & Scaling

## 44. You proposed training a "column-picker" classifier as the highest-value compute investment. What training data would you need, and where does it come from?

**What the column-picker does:**

Given a natural language question, predict which tables and columns are needed to answer it. This is a multi-label classification problem: each question maps to a subset of columns from the schema.

**Training data sources:**

| Source | Format | Volume | Quality | Notes |
|--------|--------|--------|---------|-------|
| **Production query logs** | (question, selected_columns) from accepted queries | High | High | Best source — reflects real usage |
| **Eval set gold SQL** | (question, columns_used_in_gold_sql) | ~25 cases | High | Too small for training, good for evaluation |
| **Synthetic generation** | Use LLM to generate (question, columns) from schema DDL | Unlimited | Medium | High cost to generate high-quality pairs |
| **Heuristic labeling** | Parse question, extract entity references, map to columns via NER | Unlimited | Low-Medium | Good bootstrap for cold start |

**The cold-start bootstrapping problem:**

You can't train a column-picker until you have column-picker training data, but you don't have accepted query logs until the system is in production, and the system isn't reliable enough for production until you fix column-selection errors (the problem the column-picker solves).

**Solution: Synthetic generation with heuristic validation**

1. **Generate pairs**: For each table in the schema, prompt the LLM to generate 20-50 questions that would use that table and specific columns from it. Example: "For the customers table (columns: id, email, full_name, region, created_at), generate questions like: 'List customers by region' [→ {email, region}], 'Newest customer signup' [→ {email, created_at}]"

2. **Validate with schema consistency**: Verify that generated questions are answerable from the schema and that the implied columns actually exist.

3. **Augment with production logs as they accumulate**: Once production is running, add (question, accepted_sql_columns) pairs to the training set. This is the highest-quality signal because it reflects actual user intent.

**The label format:**

```typescript
type ColumnPickerLabel = {
  question: string;
  schema_id: string;
  columns: string[];        // ["customers.email", "customers.region"]
  tables: string[];         // ["customers"]
  is_multitable: boolean;  // does this require JOIN?
};
```

**Training objective:**

A simple approach: multi-label binary classification per column (one sigmoid per column in the schema). Loss: binary cross-entropy per column, sum over columns.

A better approach: treat it as a set generation problem, like entity extraction. Use a seq2seq model that takes the question and emits a structured list of columns.

**Failure mode to watch:**

The column-picker is trained on a fixed schema. If production schemas drift (new tables, renamed columns), the column-picker's predictions silently degrade. Retrain periodically on updated schema + accumulated production logs.

---

## 45. You mentioned knowledge distillation as a way to shrink the main model. What's the distillation objective here — minimize KL divergence on SQL tokens? On reasoning tokens? How would you prevent mode collapse on hard query types?

**The distillation setup:**

- **Teacher**: gpt-5.4-mini (92% accuracy)
- **Student**: gpt-4o-mini (72% accuracy) or a smaller distilled model
- **Training data**: (question, teacher_reasoning, teacher_sql) tuples from production logs

**What to distill:**

The memo mentions minimizing KL divergence on SQL tokens — but there are actually two things to distill:

1. **SQL output (task objective)**: The student should produce SQL that gets the same result as the teacher. The objective is result-set equivalence, not token-level match.

2. **Reasoning trace (capability objective)**: The student should learn to plan before writing SQL, not just copy the teacher's SQL token sequence.

**Distillation objective design:**

```typescript
// Option A: SQL token-level KL divergence
// Student learns to match teacher's SQL token distribution
// Problem: Two correct SQL queries can be syntactically different but semantically equivalent
const sqlLoss = KL_divergence(teacher_sql_tokens, student_sql_tokens);

// Option B: Result-set equivalence loss
// Student learns that correct SQL = same result as gold
// Problem: Doesn't distinguish between "correct SQL" and "lucky wrong SQL"
const resultLoss = cross_entropy(gold_result, student_sql_result);

// Option C: Hybrid
// SQL token KL divergence + result equivalence regularization
const distillationLoss = α * KL_sql_tokens + β * result_equivalence;
```

**How to prevent mode collapse:**

Mode collapse = the student learns to produce a small set of SQL templates rather than diverse correct answers.

**Causes of mode collapse:**
- Training data skews toward simple queries (easy to generate, easy to accept)
- KL divergence on tokens rewards mimicking the teacher's style, not its correctness
- Hard queries are underrepresented in training data

**Preventing collapse:**

1. **Balanced sampling**: Ensure hard queries are over-represented in training (they're the minority class). If you sample uniformly, the student learns mostly easy patterns and fails on hard ones.

2. **Result-set equivalence as the primary objective**: Minimize the gap between student SQL result and gold SQL result, not the gap between student SQL and teacher SQL. This ensures the student learns to be correct, not to mimic.

3. **Reasoning token distillation**: Force the student to produce reasoning tokens (even if shorter than the teacher's). This prevents the student from learning to skip the planning step.

4. **Quantize the teacher**: Use the teacher's argmax SQL (not sampling), so the student doesn't learn from the teacher's exploration.

5. **Eval-set holdout**: Keep 20% of eval cases held out from training. If the student learns to memorize the training queries but fails on held-out hard cases, that's mode collapse — detected early.

**The practical distillation pipeline:**

```typescript
// 1. Collect (question, teacher_sql, gold_result) tuples
// 2. Train student to minimize: result_equivalence_loss + α * reasoning_length_loss
// 3. Validate on held-out eval set every N steps
// 4. Deploy student when eval-set accuracy gap (teacher - student) < 5%
```

---

## 46. Your example bank is synthetic and misses business logic. You proposed tapping DataBrain's query logs. What's the chicken-and-egg problem here? How do you bootstrap without production data?

**The chicken-and-egg:**

- You need a good example bank to generate good SQL
- But you don't have accepted queries (the best source for a good example bank) until the system generates good SQL
- The system generates bad SQL when the example bank is poor
- Poor example bank → bad SQL → no accepted queries → no good examples → poor example bank

**The bootstrap strategy:**

**Phase 1 — Hand-written seed (what you have now):**
Start with 25-30 hand-written examples covering canonical SQL patterns (GROUP BY, JOIN, CTEs, date filtering). These are sufficient for ~70% of queries. Accept the 30% failure rate on hard cases.

**Phase 2 — LLM-assisted example expansion:**
For each failure case in production (user rejected or heavily modified the SQL), use the LLM to generate a counterfactual example: "What is a question that would require this SQL pattern?" Add successful examples to the bank, tag them with `source: "production"`.

**Phase 3 — Production log mining:**
Once you have 100+ accepted queries, mine the logs for patterns:
- Group queries by SQL structure (CTE with 2 parts, window function, etc.)
- Within each group, find the most representative question
- Add to example bank with `source: "production_accepted"`

**Phase 4 — Active learning:**
For queries where the model's confidence is low but the user accepted anyway, or confidence is high but the user rejected, these are the most informative examples. Add them to the bank with explicit tags.

**Concrete bootstrap steps:**

1. **Seed the bank with schema-specific patterns**: For each schema, write 5-8 examples covering the main query types (aggregations, time filters, status filters, joins). This is the current state.

2. **Track example effectiveness**: For each retrieval (which examples were returned for which question), track whether the resulting query was accepted. This gives you example-level effectiveness scores.

3. **Replace low-effectiveness examples**: If an example is retrieved often but queries using it are frequently rejected, replace it with a better one.

4. **Build a cross-tenant example bank**: For multi-tenant with similar schemas, aggregate examples across tenants (anonymized) to increase coverage of edge cases.

**The key insight:** You don't need production data to start. You need production data to grow. The hand-written seed is sufficient for the initial launch. The bootstrapping becomes self-sustaining once you have even 50 accepted queries — each new accepted query either validates an existing example or adds a new pattern to the bank.

---

## 47. You said 25 cases is too few to set a reliable confidence cutoff — you'd want at least 200. How did you arrive at that number? What statistical property were you optimizing for?

**Why 25 is too few:**

With 25 cases and only 2 failures, you're trying to estimate the **confidence-accuracy mapping** with almost no data on the failure distribution.

The key statistics you need to estimate:

1. **For passing cases**: The distribution of confidence scores (mean, variance)
2. **For failing cases**: The distribution of confidence scores (mean, variance)

From these two distributions, you want to find a threshold T such that:
- If confidence ≥ T → predict "will pass" → high precision (most predicted-passing actually pass)
- If confidence < T → predict "abstain" → high recall of failures (we catch most failures)

**Statistical formulation:**

You're looking for a threshold T that maximizes a utility function. With small samples:

- **N=25, 2 failures**: The failing-case confidence distribution has 2 data points. The standard error of the mean is roughly `σ / sqrt(2)` — where σ is unknown. The estimate of the failing-case mean is extremely noisy.

- **N=200, 40 failures** (~20% failure rate typical for a good model): Now you have 40 failing cases. The standard error drops by `sqrt(2/40) = sqrt(1/20) ≈ 1/4.5`. The estimate is 4.5x more precise.

**The minimum sample size calculation:**

For a 95% confidence interval on the failing-case mean confidence with half-width `h`:

```
h = 1.96 * σ / sqrt(N_failures)
N_failures = (1.96 * σ / h)^2
```

If σ (standard deviation of confidence scores) ≈ 0.1 (based on the ~0.08 gap you observed):
- To get h = 0.05 (mean estimate ±5%): N_failures = (1.96 × 0.1 / 0.05)² ≈ 16
- To get h = 0.02 (mean estimate ±2%): N_failures = (1.96 × 0.1 / 0.02)² ≈ 96

So to get a reliable failing-case mean estimate with ±2% half-width, you need ~100 failing cases. At a 20% failure rate, that's 500 total cases. At a 10% failure rate (better model), that's 1000 total cases.

**What you lose with N=25:**

At N=25, your confidence threshold estimate has a ±10-15% half-width — essentially unusable. A threshold of 0.85 could actually be anywhere from 0.70 to 0.95 given the noise. Setting production policy based on this estimate would be guesswork.

**The practical minimum:**

For a working confidence threshold, you need at least:
- 50 failing cases (to estimate the failing distribution)
- Total sample of 200-300 cases (assuming 15-25% failure rate)

This aligns with the "at least 200" statement — it's the minimum to get a statistically meaningful threshold, not a precise one.

---

## 48. The eval set has 9 ecommerce, 8 saas_billing, and 8 support_tickets cases. Is that distribution representative of real usage? How would you construct a better eval set if given access to DataBrain's query logs?

**Current distribution:** 9/25 ecommerce, 8/25 saas_billing, 8/25 support_tickets = roughly equal distribution across three schemas.

**Is this representative?** Probably not. Real usage depends on:
- How many customers use each schema (tenant mix)
- What questions users in each domain actually ask
- The natural frequency of easy vs. hard queries per domain

Ecommerce users might ask simpler questions more often (product counts, order status). SaaS billing users might ask more complex revenue/metric questions. Support users might ask a mix. The equal distribution in the eval set likely over-represents hard queries for some domains and under-represents them for others.

**How to construct a better eval set from production logs:**

**Step 1 — Sample from production query distribution:**
```typescript
type QueryLogEntry = {
  question: string;
  schema_id: string;
  accepted_sql: string;
  user_feedback: "accepted" | "modified" | "rejected";
  latency_ms: number;
  timestamp: string;
};

// 1. Get all accepted queries from production
// 2. Stratified sample: ensure coverage across schema, difficulty (heuristic), and time period
// 3. Target: 40% easy, 40% medium, 20% hard (based on expected user distribution)
```

**Step 2 — Difficulty labeling:**
The eval set's difficulty is hand-labeled. With production logs, you could use confidence score as a proxy: low confidence → hard. Or use the SQL complexity (presence of CTEs, window functions) as an automatic labeler.

**Step 3 — Coverage constraints:**
- **SQL pattern coverage**: Ensure at least N examples of each pattern type (simple select, group by, join, CTE, window function, etc.)
- **Column coverage**: Ensure examples cover all major tables and common column combinations
- **Business logic coverage**: Include cases for each business logic rule (money conversion, status filtering, null handling, etc.)

**Step 4 — Adversarial cases:**
Mine rejected queries for patterns that broke the model. These are gold for finding edge cases. Add them to the eval set explicitly.

**The ideal eval set construction:**

```typescript
type EvalSetConstructionPlan = {
  total_size: 200;  // enough for reliable metrics
  strata: {
    by_schema: { ecommerce: 80, saas_billing: 70, support_tickets: 50 };  // proportional to usage
    by_difficulty: { easy: 100, medium: 60, hard: 40 };  // matches expected user mix
    by_pattern: { aggregate: 40, cte: 30, window_fn: 20, join: 50, simple: 60 };
  };
  adversarial_cases: 20;  // from rejected query logs
  new_feature_cases: 10;  // for schema changes or new SQL patterns
};
```

**The key principle:** The eval set should mirror the production query distribution, not the schema distribution. If 80% of production queries are against the ecommerce schema, 80% of the eval set should be ecommerce — not 36%.

---

## 49. Schema is per-tenant and varies wildly (per the problem statement). Your agent sees the full schema. For a tenant with 300 tables, what retrieval strategy would you use? What's the latency budget left after schema retrieval?

**The problem:** A 300-table PostgreSQL schema could be 30,000+ lines of DDL. Even if trimmed to just CREATE TABLE statements, that's 10,000-15,000 tokens — far too large to send every query.

**The retrieval strategy — tiered hybrid:**

**Tier 1 — Question analysis (<5ms):**
Parse the question to identify:
- Entity mentions ("orders", "customers", "revenue")
- Action words ("total", "average", "by month")
- Value constraints ("greater than 100", "in 2026")

**Tier 2 — BM25 keyword retrieval (<20ms):**
Against an index of (table_name, column_name, column_description) tokens:
- Search for entity mentions → candidate tables
- Search for action words → candidate aggregations/conditions
- Return top-K tables by BM25 score

**Tier 3 — Embedding similarity (optional, <50ms):**
If BM25 returns insufficient matches (< 3 tables), fall back to embedding similarity:
- Encode question as embedding
- Find nearest neighbor table/column embeddings
- Combine with BM25 results

**Tier 4 — Foreign key traversal (<10ms):**
From the top-K candidate tables, traverse foreign key relationships to find related tables. If the question mentions "orders" and "customers", and there's a FK from orders.customer_id → customers.id, include both tables even if "customers" wasn't explicitly mentioned.

**Latency budget analysis:**

| Step | Time budget |
|------|-------------|
| Total p95 budget | 3,000ms |
| LLM call (with trimmed schema) | ~1,500ms |
| Remaining for retrieval | ~1,500ms |
| Tier 1 (question parse) | 5ms |
| Tier 2 (BM25) | 20ms |
| Tier 3 (embedding, if needed) | 50ms |
| Tier 4 (FK traversal) | 10ms |
| **Total retrieval** | **~85ms** (well within budget) |

**The trimmed schema format:**

Instead of full DDL, send a trimmed version:
```sql
-- Only tables/columns relevant to the question
CREATE TABLE orders (id, customer_id, placed_at, status, total_cents);
CREATE TABLE customers (id, email, region);
-- No indexes, no constraints, no comments
```

This reduces the prompt from 10,000+ tokens to ~500-1,000 tokens for a typical question.

**The key systems to build:**

1. **Schema index**: Pre-compute and store (table, column, type, description, FK relationships) for each tenant's schema
2. **BM25 index**: Built on first query after schema update, updated on schema change
3. **Retrieval cache**: If the same question or a similar one was recently asked, reuse the retrieval result
4. **Fallback**: If retrieval fails to find relevant tables, fall back to full schema (with a warning flag for observability)

---

## 50. You noted NER could help classify entities for column selection. How would you implement NER for SQL column matching specifically? What are the failure modes compared to the Jaccard approach you built?

**NER for SQL column matching — what it means:**

Named Entity Recognition for SQL is slightly different from standard NER. Here, the "entities" are schema objects: tables, columns, and their relationships. The task is:

Given a question: "Show total revenue by region for 2026 orders"
→ Identify: table=orders, column=total_cents (revenue), column=region, temporal_filter=2026

**Implementation approach:**

```typescript
// Train a NER model on (question, schema) pairs
// Labels: B-TABLE, I-TABLE, B-COLUMN, I-COLUMN, B-VALUE, I-VALUE, B-TIME, I-TIME

type NERLabel = "B-TABLE" | "I-TABLE" | "B-COLUMN" | "I-COLUMN" | "B-VALUE" | "I-VALUE";

function extractEntities(question: string, schema: Schema): ExtractedEntities {
  // Use a pre-trained NER model or fine-tuned BERT
  const labels = nerModel.predict(question);
  
  // Map schema object names to entities
  const tables = extractTables(labels, schema);
  const columns = extractColumns(labels, schema);
  const timeFilters = extractTimeFilters(labels);
  
  return { tables, columns, timeFilters };
}
```

**Training data for SQL NER:**

```typescript
type NERTrainingExample = {
  text: "total revenue by region for 2026",
  labels: [
    { start: 0, end: 5, label: "B-AGG", text: "total" },  // or B-COLUMN depending on ontology
    { start: 6, end: 13, label: "B-TIME_FILTER", text: "2026" },
    { start: 17, end: 23, label: "B-TABLE", text: "orders" },
  ]
};
```

**Failure modes vs. Jaccard:**

| Failure Mode | Jaccard | NER |
|-------------|---------|-----|
| **Idempotent entities** | Drops "id", "as", "on" | Can learn to recognize these as non-entities |
| **Column name synonyms** | "revenue" ≠ "income" ≠ "sales" | Learns "revenue" and "income" both map to `total_cents` |
| **Ambiguous mentions** | "total" matches everything containing "total" | Can learn context to disambiguate (total revenue vs total count) |
| **Non-English schema** | Language-agnostic (just token overlap) | Would need training data in each language |
| **Missing entities** | Can't detect missing entities | Can flag when expected entity types are absent |
| **Over-extraction** | Always returns some match, even noise | Can learn to output NULL (no entity found) for truly novel questions |

**The key advantage of NER over Jaccard:**

Jaccard is purely lexical — it matches tokens. NER is semantic — it matches meaning to schema objects. If a user says "bucks" instead of "dollars", Jaccard doesn't connect "bucks" to the `price_dollars` column, but a well-trained NER model would.

**The key disadvantage of NER:**

NER requires training data labeled with schema object mappings. For each tenant's schema, you need enough labeled examples to train or fine-tune the model. For a new tenant with a completely novel schema, you'd need to generate training data or fall back to Jaccard. Jaccard requires zero training and works out of the box on any schema.

**Hybrid approach for production:**

1. **Jaccard as fallback**: If NER returns < 2 entities, fall back to Jaccard retrieval
2. **NER as primary**: For tenants with enough production data to train a reliable NER model, NER does the initial entity extraction
3. **Continuous improvement**: As production logs accumulate, use accepted queries as NER training data — this is the self-improving loop

**The most practical near-term use of NER:** Not replacing Jaccard, but augmenting it — use NER to pre-filter the candidate column set before Jaccard similarity, so Jaccard operates on a smaller, more relevant pool rather than the entire schema.
