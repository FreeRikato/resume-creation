# Collaboration & Production Thinking

## 38. You drew clear ownership boundaries in your memo: you own prompts, examples, repair logic, and the eval suite. Platform engineers own routing and drift alerts. Where is the most likely point of friction between those domains?

**The boundary map:**

| What | Owner |
|------|-------|
| Prompt (instructions, format, rules) | Me |
| Example bank (content, retrieval) | Me |
| Repair loop (logic, retry count) | Me |
| Eval suite (cases, grading, pass/fail) | Me |
| Model routing (which model serves which query) | Platform |
| Drift alerting (detect model changes breaking things) | Platform |
| Logging infrastructure (dashboards, telemetry) | Platform |
| A/B testing infrastructure | Platform |

**Most likely friction point: The prompt version boundary**

The friction is at the handoff contract between prompt version and routing logic. Here's the scenario:

1. **Me**: I update the prompt from v1.2 to v1.3 to fix a failure case. I test it on the eval set and it looks good.
2. **Platform**: They're routing queries to v1.2 in production. They need to know that v1.3 exists, whether it's backward-compatible, and when to switch traffic over.
3. **The friction**: If I don't clearly communicate what changed in v1.3 (prompt text diff, expected behavior diff, known regressions), platform might roll out a broken version or might not roll it out at all, thinking it's a minor change when it's actually breaking.

**Specific friction scenarios:**

1. **Token count change**: v1.3 adds a new instruction block (+200 tokens). Platform's routing layer uses prompt token count as a cost estimate. If they don't update the token count budget, routing decisions become stale.

2. **Format change**: v1.3 changes the JSON output format (adds a `tables_used` field). Platform's parser expects `{reasoning, sql, confidence}`. Without knowing about the new field, their parser silently ignores it or breaks.

3. **Drift alert calibration**: Platform sets up a nightly eval to detect drift. The eval uses the old prompt version but the production system uses the new one. Drift alerts fire because the eval and production are out of sync — but are they detecting a real drift or just a version mismatch?

4. **Confidence threshold change**: v1.3 changes the model's confidence calibration. The threshold I recommend for "abstain" changes from 0.85 to 0.80. If platform doesn't update their threshold, the abstain logic silently degrades.

**The fix:**

The handoff needs a **prompt version manifest** that platform can read programmatically:
```typescript
type PromptVersion = {
  version: string;          // e.g., "v1.3"
  prompt_hash: string;      // SHA256 of prompt text for integrity check
  expected_tokens: number;   // token count estimate for routing
  output_format: {          // schema of the JSON output
    fields: string[];
    new_fields_added?: string[];
  };
  confidence_threshold_recommended: number;  // for abstain logic
  eval_results: { pass_rate: number; on_difficulty: Record<string, number> };
  compatible_models: string[];
  breaking_changes?: string[];  // what's different from prior version
};
```

This manifest is written to a versioned endpoint that platform's routing layer queries before deploying.

---

## 39. You said you'd hand off "drift alerting" to platform engineers but you'd define the test cases they run. What format would that contract look like? How would you distinguish a drift alert from expected model behavior change?

**The test case contract format:**

```typescript
type DriftTestCase = {
  id: string;               // stable across versions
  schema_id: SchemaId;
  question: string;
  expected_sql_pattern: string;   // regex or AST pattern, not exact SQL
  expected_columns: string[];      // columns the answer must contain
  expected_pass: boolean;         // should this case pass with the gold model
  difficulty: "easy" | "medium" | "hard";
  domain_knowledge: string[];    // tags: "MRR", "null_handling", "cohort_analysis"
};

type DriftTestSuite = {
  suite_version: string;
  suite_hash: string;      // SHA256 of all test cases for integrity
  cases: DriftTestCase[];
  minimum_pass_rate: Record<string, number>;  // e.g., {easy: 0.95, hard: 0.75}
  updated_at: string;
};
```

**How platform runs drift detection:**

1. **Nightly or on-model-update**: Run the current production model against the drift test suite
2. **Compare to baseline**: Compare pass rate against the baseline established when the test suite was created
3. **Alert if delta > threshold**: If hard-case pass rate drops by >5% from baseline → drift alert

**Distinguishing drift from expected model behavior change:**

This is the hard part. A model update might intentionally change behavior (new capability, different style) that's not a regression.

| Signal | Drift Alert? | Action |
|--------|-------------|--------|
| Hard cases drop 20% pass rate | YES | Investigate immediately |
| Easy cases drop 5% pass rate | SUSPICIOUS | Check if eval set has a coincidental overlap with new training data |
| New failure on saas-008 (business logic) | SUSPICIOUS | Could be model update or could be a data distribution change |
| ALL cases drop 1% pass rate | LIKELY expected variance | Not a drift — statistical noise |

**Distinguishing criteria:**

1. **Magnitude**: A >10% absolute drop on hard cases is unlikely to be expected variance (at N=25, that would be 2+ cases changing). A <5% drop on easy cases is likely noise.

2. **Specificity**: If only one domain (e.g., saas_billing) degrades, it's more likely a targeted issue than global drift.

3. **Pattern of failures**: Drift typically shows as consistent new failure patterns (e.g., all median queries start failing). Random expected variance is scattered.

4. **Gold SQL match rate**: If the model's SQL matches the gold SQL less often, but the result sets are still equivalent (judged by a reference grader), it's not drift — the model found a different correct approach.

5. **Confidence correlation**: If failing cases also show lower confidence, the model is aware it doesn't know — that's model calibration drift, not capability drift.

**The alert contract:**

```typescript
type DriftAlert = {
  triggered_at: string;
  model_version: string;
  prompt_version: string;
  signal: {
    case_subset: "hard" | "medium" | "easy" | "all";
    metric: "pass_rate" | "confidence" | "latency";
    current_value: number;
    baseline_value: number;
    delta: number;
    delta_pct: number;
  };
  suspected_causes: string[];
  recommended_action: "investigate" | "rollback_model" | "rollback_prompt" | "update_eval_suite";
};
```

---

## 40. Your handoff contract shows {sql, confidence, status: "ok" | "abstain"}. What confidence threshold triggers "abstain"? Who decides when to change that threshold, and what's the deployment process?

**Current state:** Confidence is returned by the model but never used to trigger abstain in production. The threshold question is unresolved because 25 cases is too few to calibrate it.

**How to decide the threshold:**

The threshold should be set to maximize user utility: minimize the rate at which wrong answers are shown to users while maximizing the rate at which answers are shown (not withheld).

**Metrics to optimize:**
- **Precision at abstain**: Of cases where we abstain, what fraction would have been correct? (Want >90%)
- **Recall of abstain**: Of all wrong cases, what fraction did we abstain on? (Want high recall — catch most wrong answers)
- **Throughput**: Fraction of cases where we don't abstain (user gets an answer)

**Threshold decision process:**

1. **Collect data**: Run 200+ production queries with confidence scores and ground truth (did the user accept/modify/reject?)
2. **Plot ROC curve**: For each threshold T, compute precision at abstain and recall of abstain
3. **Choose operating point**: 
   - If false positive cost is high (wrong SQL in financial report = bad), choose T that maximizes precision even at cost of throughput
   - If false negative cost is high (users frustrated by too many abstains), choose T that maximizes throughput
4. **Set threshold**: Recommend T based on the business cost function

**Who decides:**
- **Product manager**: Defines the business cost of wrong answers vs. abstains (user experience tradeoff)
- **Data science/ML team**: Analyzes the confidence-accuracy curve and recommends T
- **Me (prompt owner)**: Provides the confidence-accuracy data and flags when the threshold should be re-calibrated (e.g., after model updates)

**Deployment process:**

```typescript
// 1. I provide: confidence-accuracy calibration data
type ConfidenceCalibration = {
  cases: { confidence: number; was_correct: boolean }[];
  recommended_threshold: number;
  precision_at_threshold: number;
  recall_at_threshold: number;
};

// 2. Product manager approves threshold T based on business tradeoff
const CONFIDENCE_THRESHOLD = process.env.CONFIDENCE_ABSTAIN_THRESHOLD ?? 0.85;

// 3. Platform implements in routing layer
function routeQuery(question, schemaId) {
  const result = agent(question, schemaId);
  if (result.status === "ok" && result.confidence < CONFIDENCE_THRESHOLD) {
    return { status: "abstain", clarification_prompt: buildClarificationPrompt(result) };
  }
  return result;
}

// 4. After 30 days, re-evaluate: does the threshold still match user behavior?
//    If acceptance rate on abstain cases is high, threshold is too conservative
//    If wrong-answer rate on non-abstain cases is high, threshold is too permissive
```

**The threshold is not a one-time decision:** It needs to be re-calibrated whenever the model changes, the prompt changes, or the user population shifts (different users = different tolerance for wrong answers).

---

## 41. You said feature engineers should wire the "clarification prompt" when confidence is low. What information would you give them? How does the frontend know what clarifying question to ask vs. just showing an error?

**What information to give feature engineers:**

```typescript
type ClarificationContext = {
  question: string;
  generated_sql: string;
  confidence: number;
  reasoning_preview: string;  // first 200 chars of model's reasoning
  missing_info?: string[];    // extracted from model's reasoning: "MRR formula unclear"
  suggested_clarifications: string[];
};
```

**How the frontend decides what to ask:**

The clarification prompt should be generated from the `reasoning` field. If the reasoning contains phrases like:
- "I assumed the status filter should be..." → Ask "Should we include cancelled orders?"
- "I used the total_cents column, but you might mean..." → Ask "Which revenue column should I use?"
- "I'm not sure whether to count trials in the MRR..." → Ask "Should trials count toward MRR?"

**The architecture:**

1. **I provide**: A function `buildClarificationPrompt(context: ClarificationContext): string` that takes the agent's output and generates a human-readable clarification question.

2. **Feature engineers wire**: A UI component that:
   - Shows the user's original question
   - Shows the model's generated SQL
   - Displays the clarification question
   - Provides suggested answers (e.g., "Include cancelled", "Exclude cancelled")

3. **The logic to generate the clarification question**:
```typescript
function buildClarificationPrompt(ctx: ClarificationContext): string {
  // Extract ambiguity from reasoning
  const ambiguities = extractAmbiguities(ctx.reasoning);
  
  if (ambiguities.length === 0) {
    return `I'm not confident about this query. Can you clarify: ${ctx.question}`;
  }
  
  return ambiguities
    .map(a => `You said "${ctx.question}". I'm unsure about: ${a}`)
    .join(". ");
}
```

**What NOT to show vs. what IS a clarification:**

| Scenario | Show clarification prompt? | Show error? |
|---------|---------------------------|------------|
| Confidence < 0.7, reasoning shows specific ambiguity | YES | NO |
| Confidence < 0.7, reasoning shows the model gave up | YES | NO |
| Syntax error (repair failed twice) | NO | YES |
| SQL runs but column count differs from gold | This is a correction, not clarification | NO |
| Confidence 0.6 but reasoning shows clear logic | Clarify anyway (low confidence is signal) | NO |

The key insight: the clarification is NOT about "error recovery" — it's about "confidence calibration with user input." When confidence is low, the user is the tiebreaker for ambiguous interpretations. This is fundamentally different from an error state where the system failed and needs to report it.

---

## 42. Your telemetry contract emits query_id, latency_ms, confidence, repair_triggered. What other signals would you want in production that you didn't log in this submission?

**Current telemetry:**
```typescript
telemetry: { query_id, latency_ms, confidence, repair_triggered }
```

**Signals missing in this submission:**

| Signal | Why it matters | How to collect |
|--------|--------------|---------------|
| **Token count (prompt + completion)** | Cost estimation per query; detect prompt bloat | From API response usage field |
| **Model version** | Attribute accuracy/latency to specific model versions | Pass as env var or config |
| **Schema size** | Understand latency scaling with schema complexity | Log number of tables + columns |
| **Example retrieval score (top-1 Jaccard)** | Know whether few-shot is finding relevant examples | Log Jaccard score of best match |
| **Repair attempt outcome** | Did repair actually fix the error? | Log `repaired: true/false` and final result |
| **User feedback (accept/reject/modify)** | Ground truth for confidence calibration | Requires frontend integration |
| **Time-to-first-token** | Measure TTFT vs total latency; detect model serving issues | Start timer at request, stop at first token received |
| **Fallback usage** | Did we fall back from JSON to raw SELECT? | Log `used_fallback: true/false` |
| **Clarification asked vs. answered** | Did asking for clarification actually result in a better answer? | Requires frontend integration |
| **Latency by phase** | Prompt build time vs. LLM time vs. repair time vs. grading time | Already partially logged (tPrompt, tRepair) |
| **SQL column count vs. gold column count** | Catch column selection errors silently | Add to CaseRunRecord |
| **Average confidence by difficulty bin** | Track whether confidence is well-calibrated across difficulty levels | Bin confidence in 0.1 increments |

**The most impactful missing signals for production:**

1. **User feedback (accept/reject/modify)**: This is the single most valuable signal for improving the system. Without it, you can't calibrate confidence thresholds, you can't find silent failures, and you can't measure real-world accuracy vs. eval set accuracy.

2. **Repair attempt outcome**: If repair is triggered but the repaired SQL still fails, you need to know this. Currently the repair failure just returns the broken SQL; the retry outcome isn't explicitly tracked.

3. **User time-to-accept**: How long did it take the user to accept/reject after seeing the result? Fast accept (<5s) with no modification = high confidence signal. Long deliberation (>30s) or many edits = the answer was useful but not quite right.

---

## 43. If a platform engineer wants to A/B test your prompt versus a new version, what do they need from you to set that up correctly? How do you avoid the two versions drifting in incompatible ways?

**What I need to provide to platform for a valid A/B test:**

```typescript
type PromptABConfig = {
  // Identifiers
  control_version: string;       // "v1.2"
  treatment_version: string;      // "v1.3"
  
  // Traffic split
  traffic_split: { control: number; treatment: number }; // e.g., 50/50
  stratification: "random" | "by_difficulty" | "by_schema"; // ensure balance
  
  // Success metrics (what platform measures)
  primary_metric: "pass_rate" | "user_acceptance_rate";
  secondary_metrics: ["latency_p95", " abstain_rate"];
  
  // Minimum runtime
  minimum_sample_per_variant: number; // e.g., 500 queries per variant
  minimum_runtime_days: number;       // e.g., 7 days
  
  // Evaluation
  eval_set_run_on_both: boolean;  // run the full eval suite on both variants
  hold_out_set: string[];         // case IDs to exclude from both (known to change)
};
```

**How to avoid version drift:**

1. **Lock the API contract**: Both prompt versions must produce the same output JSON schema (`{reasoning, sql, confidence}`). If treatment adds a new field, it must be backward-compatible (extra fields ignored by downstream).

2. **Keep the eval set stable**: The same 25 cases should be run on both variants. If you add new cases to the eval set between variants, you can't compare pass rates directly.

3. **Version everything, release nothing without a hash**: Every prompt version gets a content hash. Platform's routing layer can specify which hash it's using, so there's no ambiguity about "which version is in production."

4. **Don't let versions diverge on output format**: If control returns `confidence: 0.0-1.0` and treatment returns `confidence: "high"/"medium"/"low"`, the confidence threshold logic breaks. All versions must agree on the output schema.

5. **Communicate breaking changes explicitly**: If treatment introduces a change that affects downstream consumers (e.g., "now returns additional `tables_used` field"), this must be in the release notes and the version manifest.

**The A/B test analysis:**

```typescript
type ABTestResult = {
  control: { mean_latency_ms: number; pass_rate: number; abstain_rate: number };
  treatment: { mean_latency_ms: number; pass_rate: number; abstain_rate: number };
  p_value: number;  // statistical significance
  recommendation: "ship_treatment" | "keep_control" | "need_more_data";
};
```

The key risk: a prompt A/B test that runs for too short a time or too small a sample will produce noisy results. With a 4-point difference (72% → 76%) and N=500 per variant, the 95% CI on the difference is ~±6%, meaning you can't reliably distinguish a real improvement from noise without N=1000+ per variant. I need to communicate this to platform before they draw conclusions from a small-sample test.
