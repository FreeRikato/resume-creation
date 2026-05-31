# Experiment Results & Analysis

## 32. MiniMax-M2.7 had a p95 latency of 70 seconds. How did that affect your model selection? What does a 70s p95 mean for DataBrain's embedded analytics use case?

**The latency data:**
- MiniMax-M2.7 baseline: p95 = 70,022ms (~70 seconds), mean = 20,226ms
- gpt-5.4-mini full agent: p95 = 3,425ms, mean = 1,935ms

**How latency affected model selection:**

The 70s p95 effectively disqualifies MiniMax-M2.7 from any interactive use case regardless of accuracy. At the 95th percentile, a user waits over a minute for a single query response. For embedded analytics — where a user is in the flow of exploring data, asking follow-up questions, and building dashboards — this is unacceptable. Users abandon sessions and lose trust in the product.

The model selection decision was clear: gpt-5.4-mini is both faster AND more accurate. p95 of 3.4s is within the stated product budget (~3 seconds), and mean latency of 1.9s is comfortable for interactive use. MiniMax-M2.7 was only used for the baseline measurement to establish a cost/quality reference point.

**What 70s p95 means for embedded analytics:**

1. **User experience death**: A 70-second wait for the first result means users stop asking follow-up questions. The interactive exploration flow breaks. Even if the first answer is correct, the latency cost is measured in user abandonment.

2. **Context window pressure**: Long response times often correlate with high token counts. A 70s response might mean the model is generating very long outputs (reasoning traces, multiple SQL alternatives), which adds to token cost and potentially to output processing time.

3. **Comparison context**: The problem statement says "p95 above ~3 seconds is a product-quality bug." MiniMax's p95 is 23x the acceptable threshold. This isn't a configuration tuning problem — it's a fundamental model+system mismatch for the use case.

4. **Batch use case**: 70s p95 might be acceptable for async, batch workloads (nightly report generation) where you submit many queries and get results later. But for embedded analytics (synchronous, interactive), it fails the latency contract.

---

## 33. gpt-5.4-mini went from 60% baseline to 92% with the full agent — a 32-point improvement. But gpt-4o-mini only went from 68% to 72%. Why the different lift? What does this tell you about which models benefit most from structured prompting?

**The data:**
- gpt-5.4-mini: 60% → 92% (+32 points)
- gpt-4o-mini: 68% → 72% (+4 points)

**Why the different lift?**

The gap is explained by the structured output requirement (JSON + reasoning field) having a much larger effect on some models than others.

**gpt-5.4-mini** is a more capable model that already understands complex SQL patterns but was being underutilized by the baseline prompt (raw SQL, no reasoning scaffold). With structured JSON forcing it to plan before writing SQL, it could apply its full capability. The +32 points is a "release of suppressed performance" — the model was capable all along but the baseline prompt didn't give it the structure to perform.

**gpt-4o-mini** is a smaller/faster model that was already performing near its capability ceiling with the baseline. Structured prompting gave it a small boost (the reasoning field helped on hard cases like supp-007 and supp-008), but most of its remaining failures (72% → not passed) are capability limits — it genuinely doesn't know how to write CTEs, window functions, or complex business logic, and structured output can't create knowledge the model doesn't have.

**What this tells us about structured prompting and model capability:**

Structured prompting (forcing reasoning before output) benefits **mid-tier capable models** most. The benefit comes from:
1. Preventing the model from rushing to SQL without planning
2. Making the model's knowledge explicit and reviewable
3. Reducing "accidental" errors from token selection order

For very weak models (below a capability threshold), structured prompting helps but doesn't overcome fundamental knowledge gaps. For very strong models (above the threshold), structured prompting is less necessary because the model already plans internally.

The "sweet spot" for structured prompting is models that are **capable but underperforming** — exactly where gpt-5.4-mini was. gpt-4o-mini appears to be below that sweet spot, meaning its gains from structured prompting are limited by its underlying capability.

**Practical implication:** Before investing more in prompt engineering, check whether your model is in the "capable but underperforming" regime or the "not capable enough" regime. If it's the latter, prompt engineering has diminishing returns — you need a better model, not a better prompt.

---

## 34. Your confidence scores: passing cases averaged ~0.91 and failing cases ~0.83. The gap is small. How would you calibrate a confidence threshold from this data? What's the minimum sample size you'd want?

**The data:**
- Passing cases (23): mean confidence ~0.91
- Failing cases (2): mean confidence ~0.83

**Calibration challenge:**

With only 2 failing cases, the failing-case mean confidence (~0.83) is a terrible estimate. Two data points, both from the same 2 failing cases, gives you essentially no information about the confidence distribution of failing cases. You can't tell whether:
- The true failing-case mean is 0.83 (and these 2 were representative)
- The true failing-case mean is 0.75 (and these 2 were lucky)
- The true failing-case mean is 0.92 (and these 2 cases just happened to get high-confidence wrong answers)

**Minimum sample size:**

For a binary classifier (pass/fail based on confidence threshold), you need enough data to estimate two distributions. A practical minimum:
- **At least 50 passing cases** to estimate the passing distribution (mean, variance)
- **At least 50 failing cases** to estimate the failing distribution
- Total: **100+ cases** to get a useful calibration curve

With 25 cases and only 2 failures, the confidence threshold estimate is essentially meaningless. The 0.91 vs 0.83 gap is directionally correct (lower confidence → more failures) but you can't set a reliable threshold from it.

**How to calibrate properly:**

1. **Collect data**: Run the full agent on 200+ cases spanning diverse query types
2. **Save confidence per case**: Add confidence to `CaseRunRecord`
3. **Plot ROC curve**: For each candidate threshold T, compute:
   - True positive rate: fraction of passing cases with confidence ≥ T
   - False positive rate: fraction of failing cases with confidence ≥ T
4. **Find optimal threshold**: Choose T that maximizes (true positive rate − false positive rate), or use a fixed false-positive tolerance (e.g., "no more than 5% of abstains should be wrong answers")
5. **Validate on held-out set**: The threshold calibrated on 200 cases should be validated on a separate 50-case hold-out set

**Note on the small gap:** The 0.91 vs 0.83 gap (8 points) is actually reasonably large given that both distributions have high variance. But with N=2 for the failing distribution, you can't quantify that variance. The takeaway is: you need more failing cases to make this actionable. Aim for at least 50 failing cases before setting a production confidence threshold.

---

## 35. ecom-002 failed because the model added full_name even though it wasn't asked. The SQL ran fine, so repair didn't trigger. How would you detect this class of error programmatically without knowing the gold answer?

**The error class:** Column selection error — model returns SQL that executes successfully but includes columns that weren't asked for (and omits columns that were asked for). This is a semantic error, not a syntax error. The repair loop only triggers on syntax/schema errors, not on "wrong columns" semantic errors.

**How to detect this without the gold answer:**

**Approach 1 — Question-word-to-column matching:**
1. Parse the question to extract explicit column references: "email and region" → `{email, region}`, "signup date" → `{created_at}`
2. Parse the generated SQL's SELECT clause to extract the column list
3. Compare: does the SQL's column list match the question's referenced columns exactly?
4. If not, flag for clarification (e.g., "You asked for email and region, but your query also returns full_name. Should I remove it?")

**Approach 2 — Column usage in seed data:**
1. For each column in the schema, compute its usage frequency in the accepted query log
2. If a column appears in >80% of queries for a given question pattern, it's likely required; if <20%, it's likely noise
3. Flag columns that are statistically "rare" for a given question type as potential errors

**Approach 3 — Self-verification prompt:**
1. After generating SQL, ask the model: "You asked for [question]. Your SQL returns [columns]. Are these the right columns? If not, which should be removed/added?"
2. This is a second LLM call but it's cheap (~500 tokens) and catches column selection errors before returning the result

**Approach 4 — Cross-validation with sample:**
1. Execute the model's SQL against the sandbox
2. Execute a minimal "correct" SQL (e.g., `SELECT * FROM target_table LIMIT 1`) to see what columns exist
3. If the model's SQL references columns that are rarely used together with the question's key terms, flag it

**The simplest production fix:**
Add a post-generation validation step: parse the generated SQL's SELECT list, compare it against the question's explicit column references, and if there's a mismatch, ask the user for confirmation before executing.

This would catch ecom-002: the model returned `email, region` but the question asked for `email, region, created_at` (and included `full_name` which wasn't asked for). The validator would detect `created_at` is missing and `full_name` is extra, and surface this to the user.

---

## 36. saas-008 (net-new MRR by plan by month) failed because of missing business logic about subscription accounting. Is this a prompt engineering problem, a data problem, or a model capability problem? What's the cheapest fix?

**Root cause analysis:**

**Not a prompt engineering problem**: The question explicitly states the net-new MRR formula: "MRR added by new active subscriptions started that month minus MRR lost from subscriptions that cancelled that month, both attributed to the plan they were on." The model had all the information it needed in the question.

**Not a model capability problem**: The model produced structurally correct SQL (CTEs, GROUP BY, the right column aliases). It understood CTEs, window functions (supp-007), and complex aggregation. It has the capability to write this query — it just got the business logic wrong.

**It IS a data problem**: The model doesn't know the business rule that "a cancelled subscription should count in two months" (the month it started and the month it cancelled). This rule isn't written in the schema — it's domain knowledge about how SaaS revenue accounting works. The model can't learn it from the schema DDL because it's not there.

**What's the cheapest fix?**

**Option 1 — Add one example to the example bank (cheapest):**
Write one example query that demonstrates the two-counting rule for cancelled subscriptions. This is ~15 minutes of work. The model would then have a reference pattern to follow. This addresses the immediate failure and is the approach suggested in the memo.

**Option 2 — Prompt-level instruction (low cost):**
Add to the system prompt: "A subscription that starts and cancels in the same month contributes MRR in both the start month and the cancellation month." However, this is verbose and the model might not apply a general instruction to a specific case reliably.

**Option 3 — Schema enrichment (medium cost):**
Add a `subscription_events` table entry type that clarifies the accounting rules. The schema already has `subscription_events` (audit log). Adding a comment or a derived view that encodes the two-counting rule would make it visible to the model. But this requires schema changes per tenant.

**Verdict:** The cheapest fix is Option 1 — add one hand-written example to the bank that demonstrates the two-counting rule. Cost: ~30 minutes to write the example + verification. This is exactly what the memo recommends: "Add one example of this pattern to the example bank."

The deeper insight: this failure mode reveals the fundamental limitation of auto-generated examples — they cover SQL syntax but miss business-specific logic that real-world queries depend on. The fix isn't more synthetic examples; it's sourcing examples from production query logs where the business logic is already correct.

---

## 37. You tested 4 model providers (OpenAI, Anthropic, MiniMax, Ollama). What would it take to route easy questions to a cheap fast model and hard ones to a stronger model? How would you detect difficulty without running the strong model first?

**Why model routing matters:**

gpt-4o-mini costs $0.0006/completion token but only achieves 72% accuracy. gpt-5.4-mini costs $0.0045/completion token (7.5x more) but achieves 92% accuracy. If we could route 70% of queries (the easy ones) to the cheap model and 30% (hard ones) to the strong model, we'd get:
- 0.7 × ($0.0006 × gpt-4o-mini tokens) + 0.3 × ($0.0045 × gpt-5.4-mini tokens)
- Plus speed benefit: gpt-4o-mini is faster for the cases it handles

**What it takes to implement model routing:**

1. **Difficulty classifier**: A lightweight model (or heuristic) that predicts whether a question is easy or hard BEFORE sending to the main model. This classifier needs to be fast (<50ms) and cheap (<$0.001).

2. **Routing logic**: Based on the classifier output, route to fast or strong model. This requires a routing layer in the serving infrastructure.

3. **Fallback on classifier failure**: If the classifier marks a question as "easy" but the fast model fails (syntax error, low confidence), retry with the strong model.

**How to detect difficulty without running the strong model:**

**Option 1 — Question text heuristics:**
- Easy: COUNT/SUM with simple WHERE, single table, no joins
- Hard: CTEs, window functions, median, complex business logic (MRR, cohort analysis)

Train a fast classifier on (question_text → difficulty_label) pairs using the eval set. The classifier itself is tiny (logistic regression on unigrams/bigrams) and runs in <1ms.

**Option 2 — Self-check with fast model:**
1. Send to fast model with a "confidence check" prompt: "How confident are you that you can answer this correctly? Rate 0-1."
2. If confidence ≥ 0.85, use the fast model's answer
3. If confidence < 0.85, escalate to strong model

This is essentially using the confidence field that the model already produces! The issue is that the fast model's confidence might be miscalibrated (it thought it was right when it was wrong).

**Option 3 — Historical query similarity:**
1. Maintain a query log of (question, model_used, success)
2. For new questions, find the most similar past questions
3. If similar past questions were handled successfully by fast model → route to fast
4. If similar past questions required strong model or failed on fast → route to strong

**Option 4 — Schema complexity scoring:**
- Count tables referenced in the question
- Count join conditions implied
- Presence of SQL keywords suggesting complexity: "median", "percentile", "running total", "net new", "cohort"

**The routing decision matrix:**

| Signal | Cost | Accuracy of routing |
|--------|------|---------------------|
| Heuristic (keyword count) | <1ms, free | ~70% accuracy (rough) |
| Small classifier (logistic regression) | ~5ms, cheap | ~80% accuracy |
| Fast model self-confidence | ~500ms + fast model cost | ~75% accuracy |
| Historical similarity search | ~10ms + vector DB lookup | ~85% accuracy |

The cheapest production approach: start with a heuristic classifier (Option 1), validate it against the eval set, then iterate to a trained classifier if the heuristic accuracy is insufficient.
