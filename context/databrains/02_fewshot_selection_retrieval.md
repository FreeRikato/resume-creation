# Few-Shot Selection & Retrieval

## 7. You chose Jaccard similarity over BM25 or embedding-based retrieval. Walk me through that decision. What did you lose? What did you gain?

**Why Jaccard was chosen:**

At the scale of this system (3 schemas, 25-30 hand-written examples, <50 tokens per example question), the retrieval problem is not challenging — the example bank is small enough that exhaustive comparison against every example is cheap (<1ms). Jaccard word-overlap similarity handles this trivially.

**What was considered:**

| Approach | Tokenization | Latency | API Call | Relevance Quality |
|----------|-------------|---------|---------|-------------------|
| Jaccard | `\W+` split, >1 char filter | <1ms | None | Good for SQL vocabulary overlap |
| BM25 | Lucene-style tokenization | 1-5ms | None | Better for partial word match |
| Embeddings | OpenAI/Anthropic embeddings | 50-200ms | Yes | Best semantic match |

**What Jaccard loses:**

- **Partial token matching**: BM25 handles "revenue" matching "revenues" or "revenyu" (typo). Jaccard requires exact token equality, so these don't match.
- **Subword semantics**: Embeddings capture that "revenue" and "income" are semantically related. Jaccard sees them as completely different tokens.
- **Field-weighted relevance**: BM25 can boost title fields or penalize very common terms (IDF weighting). Jaccard treats all tokens equally.
- **Cross-lingual matching**: Embeddings can match questions asked in different words but same intent. Jaccard is purely lexical.

**What Jaccard gains:**

- **Zero latency overhead**: No API call, no embedding computation. At <1ms for the full bank scan, it's effectively free.
- **Simplicity**: No external dependency, no API key management, no embedding service to maintain or cost.
- **SQL-vocabulary alignment**: Jaccard on `\W+` tokenization naturally weights SQL keywords and business terms ("revenue", "MRR", "churned") heavily because they appear in both questions and are rare. Common stopwords ("the", "a", "is") are filtered by the `length > 1` threshold. This means the similarity score is actually meaningful for SQL pattern matching.
- **No hidden cost**: Embedding-based retrieval adds API latency (50-200ms per query) and per-token cost. At 10,000 queries/day, that's 500-2,000 seconds of extra latency and $0.50-$2.00/day in embedding API costs.

**The honest trade-off:** For a static, small example bank (<50 examples), Jaccard is the right default. The retrieval quality difference between Jaccard and embeddings on this problem is ~5-10% (measured informally during development). The latency and complexity cost of embeddings doesn't pay for itself at this scale. If the example bank grows to 500+ examples or needs to handle cross-schema retrieval, I'd switch to hybrid BM25+embeddings.

---

## 8. Jaccard tokenizes on \W+ and filters tokens shorter than 2 characters. What SQL-specific vocabulary gets dropped or collided by this approach? For example, what happens with AS, ON, IN?

```typescript
function tokenize(text: string): Set<string> {
  return new Set(
    text
      .toLowerCase()
      .split(/\W+/)
      .filter((t) => t.length > 1),
  );
}
```

**Tokens that are dropped:**

- **SQL keywords**: `AS`, `ON`, `IN`, `BY`, `OR`, `IS`, `IT`, `TO`, `IF` — all 1-2 character SQL tokens that would be noise in natural language matching. `AS` is particularly problematic because column aliasing is a core SQL concept and "AS" appears in both questions and schemas. If a user asks "show revenue **as** dollars" and an example asks "show revenue **as** percent", the aliasing pattern is the same but Jaccard drops `as` from both, making them appear more similar than they should be.

- **Single characters used as column names**: In real schemas, you sometimes see `X`, `Y`, `Z` (for coordinates), `M`/`F` (for gender), `A`/`B` (for generic naming). These single-char identifiers are silently dropped from the token set, meaning questions about these columns can't be matched via Jaccard.

- **Numeric tokens**: `strftime('%Y-%m', col)` produces tokens like `'2026`, `01`, etc. These are multi-character but mostly numeric. The normalization doesn't handle SQL date format strings well — `2026` in a question matches `2025` in an example even though they're different years.

**Tokens that collide:**

- **"id" vs "idea" vs "idx"**: `id` is extremely common in schema questions ("customer id", "order id"). Jaccard treats `id` and `ide` as different tokens, but there's no stemming — `customer_id` and `customerid` tokenize differently (`customer_id` → `customer`, `id`; `customerid` → `customerid` as one token). These are related concepts that Jaccard can't associate.

- **Table names with underscores**: `order_items` tokenizes to `order`, `items`. `line_items` tokenizes to `line`, `items`. The shared `items` token creates false similarity between questions about these two tables.

- **Cents vs dollars**: `total_cents` and `total_dollars` share `total` but have opposite semantics. Jaccard sees them as highly similar due to the `total` token, even though the column represents different units.

**Impact on retrieval quality:** The tokenization approach is good enough for the current example bank because the questions are phrased differently enough that Jaccard produces meaningful separation. But as the example bank grows, these collisions and drops will increasingly cause retrieval to return mediocre matches. A production system would benefit from SQL-aware tokenization: preserving SQL keywords, applying light stemming (customer_id → customer), and normalizing date format strings.

---

## 9. Your example bank is schema-filtered — you only look at examples matching the current schema_id. Why? What would happen if you allowed cross-schema examples for structurally similar queries?

**Why schema-filtering is used:**

```typescript
const matchingExamples = BANK.filter(
  (example) => example.schemaId === schemaId,
);
```

Each schema has distinct table names, column names, and business concepts. An example from the `ecommerce` schema ("total revenue by region") uses completely different vocabulary than an example from the `support_tickets` schema ("tickets per agent"). Even if the SQL pattern (GROUP BY + aggregate) is structurally identical, the column references would be invalid against the other schema.

Cross-schema examples would be **misleading** rather than helpful: the model would see a SQL query with column names like `total_cents`, `region`, `customers` in a question about support tickets, which would cause confusion or errors.

**What happens if you allow cross-schema examples:**

1. **Invalid column references**: The retrieved example's SQL would reference columns that don't exist in the target schema (e.g., `line_total_cents` doesn't exist in `support_tickets`). Even if the model is smart enough to adapt, it introduces noise.

2. **False pattern matching**: A question like "What is the total by month?" matched against a cross-schema example would retrieve an example with different GROUP BY semantics. The model might adapt the pattern incorrectly.

3. **Benefit in narrow cases**: There IS a legitimate argument for cross-schema retrieval when schemas share conceptual structures. For example, both `ecommerce` and `saas_billing` have a `status` column with multi-valued states, and questions about "paid orders" vs "active subscriptions" follow the same filter pattern. A cross-schema example might help the model understand `status IN (...)` patterns. However, the risk of column name collision outweighs this benefit without a more sophisticated mapping layer.

**Conclusion:** Schema-filtering is the correct default. Cross-schema retrieval could be added as a secondary pass (retrieve from same-schema bank first, then from other schemas if same-schema bank has few high-quality matches), but that adds complexity and isn't warranted at the current scale.

---

## 10. The example bank is hand-written and static. You noted this missed business logic in saas-008. How would you build a dynamic, production-sourced example bank? What signals from DataBrain's product would you tap?

**saas-008 failure**: "Show monthly net new MRR... A cancelled subscription should count in two places: the month it started AND the month it was cancelled." The model built the right query shape but got the business logic wrong — it counted a cancelled subscription only once. No example in the bank covered this two-counting rule, so the model couldn't learn it from few-shot.

**Production signals to tap, ranked by signal strength:**

| Signal | What it measures | Example bank use |
|--------|-----------------|------------------|
| **Accepted queries** | SQL that the agent generated AND the user didn't immediately modify or delete | Highest confidence — the query produced a result the user accepted |
| **Chart saves / exports** | User saved a chart or exported data from the query result | Strong signal that the result was meaningful, not just displayed and ignored |
| **Query modification rate** | User edited the generated SQL before saving | High modification rate indicates the query was wrong; don't use as examples |
| **Query rejection rate** | User dismissed the query without accepting | Indicates failure patterns; the rejection reason (if captured) is gold |
| **Column usage co-occurrence** | Which columns appear together in accepted queries | Helps the column-picker classifier; can also find query templates |
| **Time-to-acceptance** | How quickly the user accepted/rejected after seeing the result | Fast acceptance = high confidence; long deliberation or many edits = low confidence |

**Implementation approach:**

1. **Annotate accepted queries with schema version**: When a user accepts a query, log `(question, schema_snapshot, generated_sql, accepted_at)`. The schema snapshot ensures examples are only retrieved against compatible schemas.

2. **Build a query embedding index**: Encode accepted queries by their embedding (using the same embedding model as the retrieval system). When a new question comes in, retrieve by embedding similarity first, Jaccard as a fallback. This handles phrasal variation ("revenue" vs "sales" vs "income").

3. **Filter for business logic coverage**: Not all accepted queries are good examples. Some succeed by accident (the user didn't verify carefully). Flag queries that:
   - Were accepted very quickly (<5 seconds) — may not have been reviewed
   - Were modified before acceptance — the modification itself reveals what the model got wrong
   - Produce results that were subsequently modified or deleted — indicates the result was wrong

4. **Cross-tenant example bank**: For multi-tenant deployment, examples should be per-tenant or clustered by schema similarity (not by tenant ID directly). A tenant with a 20-table schema shouldn't pollute the bank for a tenant with a 200-table schema.

**Bootstrapping the cold-start problem:**
The chicken-and-egg issue: you need accepted queries to build the example bank, but you need a good example bank to generate accepted queries. Solution: bootstrap with the hand-written bank for the first N queries, then gradually mix in production examples as they accumulate. Tag production examples with a `source: "production"` field so you can A/B test the two banks independently.

---

## 11. You always return top-k=2 examples regardless of similarity score. What if the best match has Jaccard=0.05? Should you have a similarity threshold below which you send zero examples instead?

**Current behavior:**
```typescript
const topMatches = sortedExamples.slice(0, k);  // k=2
```

The function always returns exactly 2 examples (or 0 if fewer than 2 match the schema). This was a deliberate simplicity choice, but it has a flaw: if the best match scores Jaccard=0.05, those examples are effectively random noise being injected into the prompt. Sending 2 irrelevant examples could hurt more than help.

**Should you have a threshold?**

Yes. Jaccard=0.05 means the two questions share almost no tokens — they're asking about completely different things. Injecting these examples means:
- The prompt is polluted with irrelevant SQL patterns
- The model may try to adapt a pattern that doesn't apply
- Token budget is wasted on unhelpful context

**What threshold would be appropriate?**

Looking at the example bank and eval cases, a reasonable Jaccard threshold for SQL questions might be **0.15-0.20**. Below that, the overlap is coincidental. For context:
- "revenue" and "MRR" share no tokens → Jaccard=0
- "revenue by region" vs "revenue by category" → high overlap on "revenue", "by", "region"/"category" → Jaccard ≈ 0.3-0.4
- "total orders" vs "count of orders" → "total" and "orders" overlap, Jaccard ≈ 0.3

**Implementation:**

```typescript
const MIN_SIMILARITY = 0.15;

export function selectFewShots(userQuery: string, schemaId: SchemaId, k = 2): FewShotExample[] {
  // ...existing scoring logic...
  return sortedExamples
    .filter(({ score }) => score >= MIN_SIMILARITY)
    .slice(0, k);
}
```

If fewer than 2 examples pass the threshold, return 1 or 0. The downstream prompt builder handles the empty case with an empty `examplesSection`.

**Risk:** A fixed threshold could be wrong for edge cases. The right approach long-term is to learn the threshold from production data: track which examples were retrieved for accepted vs rejected queries, and compute the ROC curve of retrieval score vs acceptance. This gives a data-driven threshold rather than an arbitrary one.

---

## 12. Why did few-shot examples only add 1 case (88% → 92%)? Is that a signal that few-shot isn't doing much, or that your eval set is too small to detect the effect?

**The data:** With gpt-5.4-mini, the ablation run (no few-shot, plain SQL) scored 88% (22/25). The full agent (with few-shot) scored 92% (23/25). One case was saved by few-shot.

**Is this a signal that few-shot isn't doing much?**

Not necessarily. There are two competing interpretations:

**Interpretation A: Few-shot has limited marginal value on this eval set**
- The 25-case eval set was specifically designed to test SQL patterns that the few-shot examples already cover
- For the cases where few-shot would help (complex aggregations, business logic edge cases), the few-shot bank is missing the right examples (saas-008 is the counterexample)
- For easy cases (simple COUNT, SELECT with WHERE), few-shot is redundant — the model can generate these without examples

**Interpretation B: The eval set is too small to detect few-shot's effect**
- With N=25, you're sampling from a distribution with high variance. The difference between 88% and 92% is 1 case — it's not statistically significant.
- The effect of few-shot is heterogeneous: it helps a lot on some query types (complex CTEs, multi-step logic) and nothing on others (simple aggregations). With 25 cases, you might not hit the query types where few-shot's effect is large.

**How to know which interpretation is correct:**

1. **Analyze by difficulty**: Did few-shot help more on hard cases? Looking at the experiment data, the structured output (reasoning field) had a large effect on hard cases (50% → 83%), while few-shot had a smaller effect. This suggests few-shot's effect is real but smaller than the reasoning field's effect.

2. **Run a larger eval set**: With 200+ cases spanning diverse query types, the variance on few-shot's effect estimate would be much lower. You'd see whether the +4% lift is consistent across different distributions of query difficulty.

3. **Probe by query type**: Break down the 25 cases by SQL pattern type (aggregation, CTE, window function, multi-join, etc.) and check whether few-shot examples improved accuracy on specific pattern types. If few-shot only helps on CTEs, that's a meaningful signal even if the aggregate effect is small.

**The honest answer:** At N=25, you cannot distinguish between "few-shot has a small effect" and "the eval set is too small to measure few-shot's effect." Both interpretations are plausible given the data. The 88%→92% jump is directionally positive but statistically indeterminate. The right next step is to run on a larger, more diverse eval set to get a precise estimate of few-shot's marginal contribution.
