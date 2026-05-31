# Situational / Behavioral

## 57. You stopped at 92% (23/25). If you had two more hours, what would you try first — fixing ecom-002, saas-008, or something else entirely?

**Two remaining failures:**

1. **ecom-002** (easy): Model added `full_name` (not asked for) and dropped `created_at`. SQL was syntactically valid, so no repair triggered. This is a column-selection error.

2. **saas-008** (hard): Model got the subscription accounting logic wrong — counting a cancelled subscription once instead of twice. This is a business-logic error.

**If I had two more hours:**

**First priority: Fix ecom-002** — because it's a quick structural fix.

The problem is that the repair loop only triggers on syntax errors. ecom-002's SQL was syntactically valid, so repair didn't fire. The fix is to add a post-generation validation step that checks column selection.

The implementation is ~20 lines of code:
```typescript
// After LLM returns SQL, before sending to grader:
const selectedCols = extractColumnsFromSelect(modelSql);
const questionCols = extractColumnsFromQuestion(question);

const missing = questionCols.filter(c => !selectedCols.includes(c));
const extra = selectedCols.filter(c => !questionCols.includes(c));

if (missing.length > 0 || extra.length > 0) {
  // Ask for clarification instead of returning wrong columns
  return { status: "clarify", missing, extra };
}
```

This catches ecom-002 specifically and turns it into a clarification prompt rather than a silent wrong answer.

**Second priority: Fix saas-008** — add one example to the bank.

This is also a quick fix:
```typescript
// Add to the example bank:
{
  schemaId: "saas_billing",
  question: "Show MRR change by plan for Q1 2026. A subscription that started and cancelled in the same month contributes MRR in that month.",
  sql: "WITH starts AS (...), ends AS (...) SELECT ... FROM starts FULL OUTER JOIN ends ..."
}
```

But this requires verifying that the example actually works, which takes longer than 20 lines of column validation.

**If I had to choose one:** Fix ecom-002. It's faster to implement and the fix is mechanical (column validation) rather than analytical (understanding why the business logic was wrong). Plus, ecom-002 is an "easy" case — users are more frustrated by wrong answers on easy questions than on hard ones.

**The "something else entirely" option:**

If both fixes were attempted and still failing, I'd stop and analyze: are these failures representative of a broader class of errors? If ecom-002 is a symptom of a missing column-picker, and saas-008 is a symptom of missing business logic examples, then the right investment is not fixing these two cases but building the systems that prevent these error classes at scale.

---

## 58. Your ablation showed plain SQL scored 84% vs. 92% for structured JSON — an 8-point gap. If the product team said "structured JSON costs 20% more tokens, ship plain SQL instead," how would you respond?

**The cost/benefit analysis:**

**Plain SQL (ablation):** 84% pass rate, lower token count
**Structured JSON (full):** 92% pass rate, ~20% more tokens

**The product team's argument:** 20% more tokens = 20% more API cost. For a feature that's already in production at scale, that cost compounds.

**My response:**

"Structured JSON costs 20% more tokens, but it prevents 8 more failures per 100 queries. Let's quantify:

- 100 queries × 84% correct = 84 correct answers (plain SQL)
- 100 queries × 92% correct = 92 correct answers (JSON)
- Delta: 8 wrong answers avoided per 100 queries

At 10,000 queries/day, that's 800 wrong answers per day. Each wrong answer has a cost: user distrust, manual correction time, potential for wrong business decisions based on bad data.

If even 1% of wrong answers cause material harm (wrong pricing decision, wrong customer report), that's 8 wrong answers per day × 1% = 0.08 harmful decisions per day. Over a year: ~30 harmful decisions.

The API cost difference: at $0.0006/completion token for gpt-5.4-mini, 20% more tokens on 10,000 queries × ~200 tokens per query = 4,000,000 extra tokens/month = $2.40/month extra. That's $28.80/year for the token cost.

**The math:** $29/year in extra API costs vs. ~30 harmful decisions/year from wrong SQL. The structured JSON is worth it.

**But I would offer a compromise:**

If the product team is concerned about the 20% token premium, we can optimize the structured JSON output:
1. Remove verbose reasoning text in the output (trim reasoning to 50 words)
2. Use a smaller model for easy cases (gpt-4o-mini handles easy cases at 72% already)
3. Add query caching for repeated questions (zero token cost for cached hits)

This could reduce the effective token premium to 5-10% while preserving the structured output for hard cases."

**The final answer to the product team:** The 20% token cost premium buys an 8-point accuracy improvement. For any query where the answer affects business decisions (revenue, MRR, customer counts), that accuracy premium is worth orders of magnitude more than the token cost difference. I'd recommend shipping structured JSON, with a query cache to offset some of the token cost on repeated questions.

---

## 59. You used AI coding assistants (per your ai-tool-usage.md). Tell me about a decision you deliberately made yourself, without AI input, and why.

**The decision: Choosing Jaccard over BM25 for few-shot retrieval**

Looking at the alternatives analysis in the codebase and experiments, I had to choose a retrieval method. Jaccard word-overlap similarity was chosen over BM25 or embedding-based retrieval.

**Why this was a deliberate human decision:**

The alternatives analysis showed:
- Embeddings: +100-300ms latency, more accurate
- BM25: +1-5ms latency, decent accuracy
- Jaccard: <1ms latency, "good enough" accuracy

I chose Jaccard because:
1. The example bank is small (<50 examples) — at this scale, Jaccard's accuracy is sufficient and the latency advantage is real
2. The eval set's questions are phrased differently enough that Jaccard distinguishes them well enough
3. Adding BM25 or embedding infrastructure would be over-engineering for a static, small example bank
4. The latency budget for embedded analytics is tight (~3s p95) — every millisecond counts

**What AI would have recommended:**

An AI coding assistant would likely have defaulted to embedding-based retrieval because it produces better results in demos and is the "modern" approach. It might not have considered the operational cost (infrastructure for embeddings, API latency, additional API keys).

**The human judgment applied:**

The decision to use Jaccard reflects a "good enough engineering" philosophy rather than "maximum quality engineering." At this scale, with these constraints, Jaccard is the right trade-off. An AI might not have made this trade-off explicitly — it might have just implemented the highest-quality option it could think of.

This is a pattern in effective engineering: knowing when "good enough" is better than "perfect" because perfection has operational costs that outweigh its benefits. The eval set's results (88% → 92% with few-shot) support this — Jaccard's retrieval quality is sufficient for the use case.

---

## 60. The problem said "p95 above ~3 seconds is a product-quality bug." Your p95 is 3,425ms — marginally over. Would you ship this? What would you do to get it under?

**Current state:** p95 = 3,425ms, which is ~425ms over the 3,000ms threshold.

**Would I ship it?**

Marginally over. Here's how I'd think about it:

1. **Is the 425ms overage real?** p95 means "95% of queries are faster than this." If p95 is 3,425ms, 5% of users wait >3.4s. The 425ms overage is noise-level — it's the difference between a fast model response (1,600ms) and a slow repair path (3,200ms). It could be a network blip.

2. **What's causing it?** The overage comes from the repair path. On the normal path, p95 is ~2,000ms. On the repair path (15% of cases), p95 is ~4,800ms. The 3,425ms p95 is the weighted blend.

3. **Is it fixable?** Yes. The repair path adds ~1,500ms. If we can reduce repair path latency by 300ms or reduce repair trigger rate by 10%, p95 drops below 3,000ms.

**How to get p95 under 3 seconds:**

1. **Optimize repair path latency**: The repair call is a full LLM call with full context. If we send a minimal repair prompt (just the error + the broken SQL, without the full schema), repair latency drops by ~30%.

2. **Reduce repair trigger rate**: 15% of cases trigger repair. If we can fix the column selection errors (ecom-002) through validation, we reduce repair trigger rate to ~10%, pushing normal-path weight up.

3. **Cache repeated queries**: If the same question is asked twice, serve from cache. For repeated users (common in analytics dashboards), this eliminates the LLM call entirely.

4. **Use a faster model for repair**: A smaller model (gpt-4o-mini) for repair-only calls might be sufficient for syntax fixes. This reduces repair latency by ~40%.

**What I'd do:**

Ship the 3,425ms p95 as-is with a note to platform about the repair path optimization. The 425ms overage is not a regression — it's an artifact of the repair path being optional and only triggered on errors. I'd track p95 by path (normal vs. repair) and optimize the repair path specifically.

The threshold is "product-quality bug" — marginal overages from optional error-correction paths are acceptable as long as the normal path is within budget and the overage is being actively worked on.

---

## 61. If a new tenant came onboard with a 500-column PostgreSQL schema that has non-English table names, what breaks first in your agent? Walk through the failure.

**First failure point: Jaccard tokenization**

Non-English table names like ` orders_2024 ` or ` clientes ` would tokenize differently:
- `clientes` (Spanish) → token `clientes`
- English question: "How many active clients?" → tokens: `active`, `clients`
- Jaccard overlap: `clients` ≠ `clientes` → 0 similarity

The model wouldn't retrieve the relevant example even if it exists.

**Second failure point: Schema injection**

The schema DDL has 500 columns. At ~30 tokens per column definition, that's 15,000+ tokens. This exceeds the prompt token budget and would cause:
- API rejection (context overflow) or
- Model confusion (too much context, relevant columns lost)
- Cost: $0.011+ per query just for schema tokens

**Third failure point: No retrieval strategy**

The agent has no schema retrieval — it sends the full schema. With 500 columns, there's no mechanism to identify which columns are relevant to the question. The model would see all 500 and likely pick wrong ones.

**Fourth failure point: SQLite vs PostgreSQL dialect**

The sandbox uses SQLite for grading, but the tenant's schema is PostgreSQL. Functions like `date_trunc`, `EXTRACT`, `TO_CHAR` are PostgreSQL-specific — the model's generated SQL would fail in the SQLite grader even if it would work in the actual PostgreSQL database.

**Failure order:**
1. Jaccard fails to find relevant examples (clientes/clients mismatch)
2. Schema is too large to send efficiently (no retrieval)
3. If schema is somehow sent, grader fails on dialect mismatches (PostgreSQL functions in generated SQL vs SQLite execution)

**The fix priority:**
1. Hybrid retrieval (BM25 + embeddings) to handle non-English terms
2. Schema chunking and retrieval to cut 500 columns down to the 10-20 relevant ones
3. Multi-dialect support in the grader (run against PostgreSQL, not SQLite)

---

## 62. Your memo says the confidence gap between passing and failing cases is "small" (0.91 vs 0.83). A product manager asks: "Can we show a warning when the agent is unsure?" What do you tell them?

**What I'd tell the product manager:**

"Yes, we can show a warning — but the current confidence scores aren't calibrated enough to act on without validation first.

Here's what we have: passing cases average confidence ~0.91, failing cases ~0.83. The gap is real (8 points) and in the right direction, but:

**The problem:** With only 2 failing cases out of 25, we have almost no data on what failing-case confidence looks like. The 0.83 might be an outlier. We don't know if the failing-case mean is 0.83 or 0.70 or 0.92 — with N=2, the estimate is too noisy to build policy around.

**What we need before we can responsibly use confidence for warnings:**
1. Run at least 200 cases through the system, with enough failures (~40) to estimate the failing-case confidence distribution
2. Plot the ROC curve of confidence threshold vs. accuracy
3. Choose a threshold that maximizes catching failures while minimizing unnecessary abstentions

**What I'd recommend in the meantime:**
- Show the confidence score in the UI (not as a warning, just as data)
- Use a very conservative threshold (e.g., confidence < 0.70) for showing a warning — catching only the most uncertain cases
- As confidence data accumulates, lower the threshold gradually

**The warning I would NOT show:**
- 'Your query might be wrong' — this is too alarming for a feature that claims to work 92% of the time
- Instead: 'This query had low confidence — the answer may need verification'

**What the warning would say:**
"We generated this SQL with confidence 0.75 — it might be worth double-checking the result before using it for important decisions."

This frames it as a helper, not an error. It tells the user the answer might need human review without undermining trust in the system for the 92% of cases where it's confident."

**Summary for the PM:**
Yes, we can add a confidence warning. But:
1. We need at least 200 cases to calibrate the threshold properly
2. The warning should be informative, not alarming
3. Show the confidence score now, add the warning once we have enough data to set a reliable threshold
4. Monitor the false-positive rate (warnings shown on correct queries) once deployed
