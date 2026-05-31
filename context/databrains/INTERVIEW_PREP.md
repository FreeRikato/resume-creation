# Databrain Interview Prep

---

## SELF INTRODUCTION (60-75 seconds)

> ICE framework — ~140 words, ~65 seconds at moderate pace

**I — Introduction**
Hi, I'm Aravinthan — Full-Stack AI Engineer, M.Sc Data Science, 2+ years building
production AI systems. I'm genuinely excited to be here.

**C — Compelling Story**
My work has always lived at the boundary where AI meets reliability. At RootQuotient I
shipped Node.js APIs, a React Native–Unity bridge, and earned a company-wide Impact Award
for root-causing an Android memory crash through deep profiling — not guessing, not
patching the surface, but finding the exact memory pressure point and fixing it. The
take-home put me in that same mode: reasoning about repair loop latency budgets, why
result-set grading can't catch semantic errors in production, when Jaccard breaks and
what replaces it, how to calibrate confidence thresholds without enough failure data yet.

**E — Engaging Aspiration**
Databrain is solving the 'Stripe for analytics' problem — and the differentiation isn't
charts, it's multi-tenant query architecture, semantic modeling, and AI reliability under
real constraints. Those are exactly the hard problems I want to work on, and I think I
can contribute from day one.

---

## TOP QUESTIONS & TALKING POINTS

### Architecture & System Design

**Q1 — Walk me through your pipeline end-to-end**

3-phase: Prompt Construction → LLM Call → Repair Loop.

- Phase 1: Schema DDL loaded from disk, Jaccard few-shot selector picks top-2 examples
  from in-memory bank filtered by schema_id
- Phase 2: `callLLM` sends (schema + examples + question + output format) → model returns
  `{reasoning, sql, confidence}` JSON
- Phase 3: Generated SQL dry-runs in SQLite sandbox. On error: one repair call with the
  error message appended. If repair also fails → return broken SQL, grader records it.

Why 3 phases? Each can be independently optimized, ablated, or swapped. Repair only
fires on the error path so normal-case latency is predictable.

---

**Q2 — Why not multi-agent or plan-and-execute?**

- **Multi-agent rejected**: Adds 2x latency, coordination overhead, and doesn't solve the
  actual failures (saas-008 = missing business logic, ecom-002 = wrong columns). A
  separate planner can't learn business rules it hasn't seen.
- **Plan-and-execute rejected**: 2-4x latency per query. Product budget is p95 < 3s.
- **RAG for schema rejected**: At 6-7 tables / 1,800 tokens, full injection is fine.
  Deferred until schemas grow to 50+ tables.

---

**Q4 — 500 tables — what happens? When do you add retrieval?**

Current cost at 500 tables: ~20,000 tokens, ~$0.015/query, plus "lost-in-the-middle"
degradation. Threshold for retrieval: ~30-50 tables.

Retrieval design:
1. Column-level chunking (each table as an individual chunk)
2. Hybrid: BM25 (exact token match) + embeddings (semantic match)
3. FK traversal to include related tables even if not mentioned
4. Should add <50ms — well within the 1,500ms latency budget post-LLM

---

**Q5 — getSandboxDb singleton: concurrent races?**

The module-level registry is shared. Two concurrent runs can:
1. Both see `undefined`, both create DB, second one overwrites registry → orphaned
   instance
2. One `resetSandbox` call while another is mid-query → query on closed handle

Fix options:
- Simplest: process isolation (separate Node.js process per run, each has own registry)
- Better: factory pattern `SandboxManager` class with explicit lifecycle
- Most robust for concurrent within-process: mutex-protected double-checked init

---

### Few-Shot Selection & Retrieval

**Q7 — Why Jaccard over BM25 or embeddings?**

| Method | Latency | Infra | Accuracy |
|--------|---------|-------|----------|
| Jaccard | <1ms | None | Good enough |
| BM25 | 1-5ms | None | Better |
| Embeddings | 50-200ms | API + $$$ | Best |

At <50 examples, Jaccard exhaustive scan is free. The ~5-10% accuracy difference from
embeddings doesn't pay for itself at this scale. If bank grows to 500+ examples or
needs cross-schema retrieval → switch to BM25+embeddings hybrid.

---

**Q11 — Fixed k=2 regardless of similarity score?**

Flaw: if best match scores Jaccard=0.05, injecting those 2 examples is noise, not help.
Fix: add threshold (~0.15-0.20). Below it, return 0 examples. Should be learned from
production data, not hard-coded.

---

### Prompt Engineering & Structured Output

**Q13 — Why JSON `{reasoning, sql, confidence}` as primary format?**

Empirical: ablation (plain SQL, no reasoning) scored 84%, 50% on hard cases. Full JSON
scored 92%, 83% on hard. The +33% on hard cases came from forcing chain-of-thought
reasoning *before* SQL generation. Reasoning field = forced planning step.

Confidence field = downstream signal for abstain/clarify logic.

---

**Q14 — How did reasoning fix supp-007 (median) and supp-008 (two-filter)?**

- **supp-007**: Without reasoning, model tries `PERCENTILE_CONT` (PostgreSQL, invalid in
  SQLite) or `AVG` (not median). With reasoning, it explicitly thinks "SQLite doesn't
  have MEDIAN(), I need ROW_NUMBER window function trick" before writing SQL.
- **supp-008**: Without reasoning, model picks one of two conditions (`is_active=TRUE`
  OR `hired_at <= date`), not both. With reasoning, it maps "active throughout 2026" →
  two separate WHERE constraints.

---

**Q16 — Did "Select ONLY the columns asked for" fix ecom-002?**

No. The model's training prior overrides the instruction — it added `full_name` because
it's "standard" for a customer query. NL instructions are weaker than model priors.

Real fix: explicit column validation post-generation (parse SELECT clause, compare
against question-mentioned columns), or a trained column-picker classifier.

---

### Validation & Repair Loop

**Q21 — Example query that passes dry-run but is semantically wrong?**

Missing WHERE filter on status. SQL executes fine (no schema error) but counts
cancelled/refunded orders toward revenue. Only the grader catches it — because it has
the gold SQL to compare against. In production, there's no gold SQL.

This is the fundamental limitation: result-set grading validates correctness against the
eval, but can't detect semantic errors in production without user feedback.

---

**Q20 — Why only one repair retry?**

- 15% of cases trigger repair, adding ~1,500ms
- A second retry on the repair path would push p95 to 5,000ms+, over budget
- The 2 cases that fail after repair (ecom-002, saas-008) fail for semantic/logic reasons
  — a second retry on the same prompt won't help. They need better prompting or examples.

---

### Grader & Evaluation Design

**Q25 — Result-set equivalence over exact SQL matching?**

Exact matching fails correct queries that differ in alias names, column order, whitespace,
or `COUNT(*)` vs `COUNT(1)`. Result-set equivalence is the right semantic test.

Concrete example: gold returns `revenue_dollars`, model returns `total_revenue_dollars`
for the same SUM value → same result set, different SQL.

---

**Q27 — Column-name stripping hides what bugs?**

The grader does `Object.values(row)` and discards column names. This hides:
- Wrong column that has the same values as the correct column (coincidental in seed data)
- Transposed columns (grader sees same values, different order)

In production with real tenant data, this could cause silent false positives. Fix: also
compare column names (case-insensitive) alongside values.

---

### Experiment Results & Analysis

**Q33 — Why did gpt-5.4-mini get +32pt lift vs gpt-4o-mini getting +4pts?**

gpt-5.4-mini was "capable but underperforming" — it knew SQL patterns but the baseline
prompt didn't give it structure to apply them. Structured JSON released its suppressed
performance.

gpt-4o-mini was at its capability ceiling. Its failures are knowledge gaps (CTEs, window
functions, business logic) — structured output can't create knowledge the model doesn't
have.

Key insight: structured prompting benefits mid-tier capable models most. If the model
is below capability threshold, better prompting has diminishing returns — you need a
better model.

---

**Q36 — saas-008: prompt problem, data problem, or capability problem?**

It's a **data problem** (domain knowledge). The question explicitly stated the formula,
the model has capability to write CTEs — it just doesn't know the subscription accounting
rule that cancelled subscriptions count in two months.

Cheapest fix: add one hand-written example to the bank showing the two-counting rule
(~30 minutes). Deeper fix: mine production logs for accepted queries covering this
pattern.

---

### Collaboration & Production

**Q38 — Biggest friction point between prompt ownership and platform?**

The prompt version boundary. If I update the prompt:
- Token count changes → platform's cost estimate is stale
- Output format changes → platform's parser breaks silently
- Confidence calibration changes → abstain threshold is wrong

Fix: a **prompt version manifest** (JSON with hash, token count estimate, output schema,
recommended confidence threshold, eval results, breaking changes) that platform reads
before deploying.

---

**Q40 — What confidence threshold triggers "abstain"?**

Currently unresolved — 25 cases is too few (only 2 failures). Need:
- At least 50 failing cases to estimate failing-case confidence distribution
- Plot ROC curve of threshold vs. (precision at abstain, recall of failures)
- PM decides the business cost tradeoff (wrong answers vs. too many abstentions)

The threshold is not a one-time decision — it re-calibrates whenever model or prompt
changes.

---

### ML Thinking & Scaling

**Q37 — Route easy → cheap model, hard → strong model. How to detect difficulty?**

Without running the strong model first:
1. **Keyword heuristic** (<1ms): CTEs, window functions, "median", "net new", "cohort" →
   hard; simple COUNT/SUM → easy. ~70% routing accuracy.
2. **Tiny trained classifier** (~5ms): Logistic regression on question unigrams/bigrams.
   ~80% accuracy.
3. **Self-confidence** from fast model: use the `confidence` field it already returns.
   If < 0.85, escalate. But fast model confidence may be miscalibrated.
4. **Historical similarity**: lookup past queries, see which model handled them. ~85%
   accuracy with a vector DB.

Start with Option 1 (heuristic), validate against eval set, iterate.

---

**Q49 — 300-table schema: what retrieval strategy?**

Tiered hybrid:
1. Question entity extraction (<5ms)
2. BM25 against (table_name, column_name) index (<20ms)
3. Embedding similarity fallback if BM25 gives <3 tables (<50ms)
4. FK traversal to pull related tables (<10ms)
Total retrieval: ~85ms — well within the 1,500ms budget left after the LLM call.

Trimmed schema format: just the relevant table CREATE statements, no indexes/comments.
Reduces from 10,000+ tokens to ~500-1,000 tokens.

---

### Situational & Behavioral

**Q58 — PM says "plain SQL costs 20% fewer tokens, ship it instead of JSON"**

Counter with math: 20% fewer tokens saves ~$29/year at 10K queries/day. The 8-point
accuracy improvement prevents 800 wrong answers/day. Even if 1% cause material harm,
that's 30 harmful decisions/year vs. $29 in savings.

Offer compromise: trim reasoning output to 50 words (reduces token overhead), cache
repeated queries (zero cost for cache hits), route easy cases to cheaper model. Can cut
the effective premium to 5-10% while keeping JSON for hard cases.

---

**Q60 — p95 = 3,425ms, threshold is 3s. Ship it?**

Yes, with a note. The overage comes from the 15% repair path (p95 ~4,800ms on that
path). Normal-path p95 is well under 3s. The 425ms overage is a blended artifact.

To get under 3s: trim repair prompt (skip full schema, only send the relevant table + the
error → -30% repair latency), cache repeated queries, reduce repair trigger rate via
column validation. Track p95 separately by path (normal vs. repair) so the repair path
optimization is visible.

---

**Q62 — PM asks: "Show a warning when agent is unsure?"**

Tell them: the mechanism is sound but the threshold isn't calibrated yet (only 2 failing
cases, N=25 is too small).

Immediate action: show the confidence score in the UI as data. Use a very conservative
threshold (< 0.70) for the warning. As data accumulates over 200+ cases, lower the
threshold based on the ROC curve.

Warning text: *"This query had low confidence — worth double-checking before using
it for important decisions."* — informative, not alarming. Not "might be wrong".

---

## KEY THEMES TO NAIL

1. **Latency budget awareness** — know the 3s p95 budget and where every millisecond
   goes (LLM call, repair, schema retrieval)

2. **Scale cliff** — you know exactly when the current design breaks (30-50 tables for
   schema, 500+ examples for Jaccard, 200+ cases for confidence calibration)

3. **Honest about eval limitations** — result-set grading can't catch semantic errors in
   production; N=25 is too small for many conclusions; distinguish "eval passes" from
   "production correct"

4. **The business logic gap** — saas-008 is not a prompt or capability problem, it's a
   domain data problem. The fix is production log mining, not better prompting.

5. **Structured output = forced chain-of-thought** — the reasoning field isn't just
   metadata, it's the planning step that prevents the model from jumping to SQL without
   thinking through table selection, join structure, and aggregation logic.

6. **Ownership boundaries** — you own prompts/examples/eval; platform owns routing/
   logging/A/B infra. The friction point is the prompt version manifest / handoff contract.

---

## DATABRAIN COMPANY PITCH (if asked "why us?")

"Before the take-home, I was already thinking about exactly this problem: how do you
build a scalable, multi-tenant Text-to-SQL system that handles semantic caching without
cross-tenant leakage, validates SQL as schemas evolve, and stays within latency budgets?

Databrain is solving the 'Stripe for analytics' problem — abstracting the entire
analytics layer so SaaS companies don't need to become BI companies. What I find most
interesting is that the differentiation isn't charts — it's multi-tenant query
architecture, semantic modeling, and AI reliability. Those are exactly the hard problems
I want to work on."
