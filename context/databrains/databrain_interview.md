Interview Questions: DataBrain NL→SQL Take-Home

🏗️ Architecture & System Design

1. Walk me through your agent pipeline end-to-end — from receiving a question to returning SQL. What are the phases and why did you structure them that way?
2. You chose a 3-phase pipeline: prompt construction → LLM call → repair. What did you consider but reject? For example, why not a multi-agent decomposition or a plan-and-execute approach?
3. Your agentFn and ablationFn are nearly identical except for the output format. Why not a single function with a flag? Was this a deliberate seam or incidental duplication?
4. The agent receives the full schema DDL on every call. What's the latency/cost implication of this at scale with 500 tables? At what schema size would you add retrieval, and what would that look like?
5. You have a registry-based singleton sandbox (getSandboxDb). What breaks if two eval runs happen concurrently? How would you fix it?
6. Explain the data flow from evalset.jsonl → grader.ts → run-eval.ts → experiments/*.json. Where could this pipeline fail silently?

---
🔍 Few-Shot Selection & Retrieval

7. You chose Jaccard similarity over BM25 or embedding-based retrieval. Walk me through that decision. What did you lose? What did you gain?
8. Jaccard tokenizes on \W+ and filters tokens shorter than 2 characters. What SQL-specific vocabulary gets dropped or collided by this approach? For example, what happens with AS, ON, IN?
9. Your example bank is schema-filtered — you only look at examples matching the current schema_id. Why? What would happen if you allowed cross-schema examples for structurally similar queries?
10. The example bank is hand-written and static. You noted this missed business logic in saas-008. How would you build a dynamic, production-sourced example bank? What signals from DataBrain's product would you tap?
11. You always return top-k=2 examples regardless of similarity score. What if the best match has Jaccard=0.05? Should you have a similarity threshold below which you send zero examples instead?
12. Why did few-shot examples only add 1 case (88% → 92%)? Is that a signal that few-shot isn't doing much, or that your eval set is too small to detect the effect?

---
📝 Prompt Engineering & Structured Output

13. Your main agent asks for JSON {reasoning, sql, confidence} while your ablation asks for a raw SQL code block. Why did you make structured JSON output the primary format? What specifically did you expect from the reasoning field?
14. The reasoning field fixed 2 hard cases (supp-007, supp-008). Can you explain mechanically why? What would those models have done differently without it?
15. Your parseAgentResponse function has a fallback chain: JSON extraction → fenced block → raw SELECT. What are the failure modes of each fallback? When does the fallback produce a result that silently passes the grader but is semantically wrong?
16. You instruct the model to "Select ONLY the columns the question asks for." Did this rule fully solve ecom-002? If not, why not, and what would?
17. You use temperature: 0 for all calls. What's the tradeoff? Is there any case in your eval set where non-zero temperature would have helped?
18. Anthropic's API doesn't support role: "system" in the messages array, so you remap it to role: "user". What effect does that have on the model's behavior versus a true system prompt?

---
🔧 Validation & Repair Loop

19. Your repair loop uses the same LLM that generated the broken SQL. Why not switch to a stronger model for the repair call? What would you need to implement that?
20. The repair loop only retries once. How did you decide on a single retry? What data would you need to decide whether 2 retries would improve accuracy without blowing the latency budget?
21. The sandbox dry-run catches syntax and schema errors but not semantic errors. Can you give an example of a query that passes the dry-run but returns wrong results? Does your grader catch it?
22. repairSqlPlain and repairSql are nearly duplicated — one for the plain-SQL ablation, one for JSON format. What design would eliminate this duplication while keeping the ablation clean?
23. The repair call sends the original conversation context plus the error. What's the token cost of this? Could it exceed the model's context window on a very large schema?
24. The resetSandbox function closes and recreates the DB. When would you call it during a real eval run? What happens to test isolation if you don't?

---
✅ Grader & Evaluation Design

25. Why did you choose result-set equivalence over exact-string SQL matching? Give a concrete example from your eval set where two syntactically different queries produce the same result.
26. Your normalizeValue function rounds floats to 4 decimal places and lowercases strings. Walk me through a case where this normalization could cause a false positive (a pass when the results are actually different).
27. Your grader strips column names entirely — it only compares values. What class of bugs does this hide? When would this matter in production but not in your eval?
28. The sortRows function sorts by serialized values to handle unordered result sets. What happens if two rows have the same values in different columns? Is this a real edge case in your eval set?
29. You have a GOLD_SQL_ERROR path in the grader. When would the gold SQL itself fail? What does that tell you about your test data quality?
30. Your RunSummary breaks results down by difficulty (easy/medium/hard). How was difficulty defined for the eval set? Is it the right axis? What other breakdowns would give more signal?
31. You ran three configurations: baseline, ablation (plain SQL), and full agent. Why not run more ablations — e.g., no repair loop, or no schema pruning? What would the ideal ablation matrix look like?

---
📊 Experiment Results & Analysis

32. MiniMax-M2.7 had a p95 latency of 70 seconds. How did that affect your model selection? What does a 70s p95 mean for DataBrain's embedded analytics use case?
33. gpt-5.4-mini went from 60% baseline to 92% with the full agent — a 32-point improvement. But gpt-4o-mini only went from 68% to 72%. Why the different lift? What does this tell you about which models benefit most from structured prompting?
34. Your confidence scores: passing cases averaged ~0.91 and failing cases ~0.83. The gap is small. How would you calibrate a confidence threshold from this data? What's the minimum sample size you'd want?
35. ecom-002 failed because the model added full_name even though it wasn't asked. The SQL ran fine, so repair didn't trigger. How would you detect this class of error programmatically without knowing the gold answer?
36. saas-008 (net-new MRR by plan by month) failed because of missing business logic about subscription accounting. Is this a prompt engineering problem, a data problem, or a model capability problem? What's the cheapest fix?
37. You tested 4 model providers (OpenAI, Anthropic, MiniMax, Ollama). What would it take to route easy questions to a cheap fast model and hard ones to a stronger model? How would you detect difficulty without running the strong model first?

---
🤝 Collaboration & Production Thinking

38. You drew clear ownership boundaries in your memo: you own prompts, examples, repair logic, and the eval suite. Platform engineers own routing and drift alerts. Where is the most likely point of friction between those domains?
39. You said you'd hand off "drift alerting" to platform engineers but you'd define the test cases they run. What format would that contract look like? How would you distinguish a drift alert from expected model behavior change?
40. Your handoff contract shows {sql, confidence, status: "ok" | "abstain"}. What confidence threshold triggers "abstain"? Who decides when to change that threshold, and what's the deployment process?
41. You said feature engineers should wire the "clarification prompt" when confidence is low. What information would you give them? How does the frontend know what clarifying question to ask vs. just showing an error?
42. Your telemetry contract emits query_id, latency_ms, confidence, repair_triggered. What other signals would you want in production that you didn't log in this submission?
43. If a platform engineer wants to A/B test your prompt versus a new version, what do they need from you to set that up correctly? How do you avoid the two versions drifting in incompatible ways?

---
🧠 ML Thinking & Scaling

44. You proposed training a "column-picker" classifier as the highest-value compute investment. What training data would you need, and where does it come from? What does the label look like?
45. You mentioned knowledge distillation as a way to shrink the main model. What's the distillation objective here — minimize KL divergence on SQL tokens? On reasoning tokens? How would you prevent mode collapse on hard query types?
46. Your example bank is synthetic and misses business logic. You proposed tapping DataBrain's query logs. What's the chicken-and-egg problem here? How do you bootstrap without production data?
47. You said 25 cases is too few to set a reliable confidence cutoff — you'd want at least 200. How did you arrive at that number? What statistical property were you optimizing for?
48. The eval set has 9 ecommerce, 8 saas_billing, and 8 support_tickets cases. Is that distribution representative of real usage? How would you construct a better eval set if given access to DataBrain's query logs?
49. Schema is per-tenant and varies wildly (per the problem statement). Your agent sees the full schema. For a tenant with 300 tables, what retrieval strategy would you use? What's the latency budget left after schema retrieval?
50. You noted NER could help classify entities for column selection. How would you implement NER for SQL column matching specifically? What are the failure modes compared to the Jaccard approach you built?

---
💻 Code Quality & Engineering

51. You have two parallel call stacks: callLLM / callLLMPlain and repairSql / repairSqlPlain. What refactoring would you do if you had another hour?
52. getSandboxDb is a module-level singleton registry. What are the implications for running the eval suite in parallel processes? How would you make it thread-safe or process-safe?
53. Your parseAgentResponse strips <think> blocks from reasoning models. Why is that necessary? What happens if you don't strip them?
54. The extractSqlFallback function picks the last SELECT statement in the response. Why last rather than first? Can you construct a model response where this gives the wrong query?
55. You use better-sqlite3 for the sandbox. Why synchronous SQLite rather than an async driver? What would change if you needed to run the grader against a real PostgreSQL instance?
56. Your run-eval.ts uses a sequential for...of loop over eval cases. What would concurrent execution look like? What are the risks?

---
🎯 Situational / Behavioral

57. You stopped at 92% (23/25). If you had two more hours, what would you try first — fixing ecom-002, saas-008, or something else entirely?
58. Your ablation showed plain SQL scored 84% vs. 92% for structured JSON — an 8-point gap. If the product team said "structured JSON costs 20% more tokens, ship plain SQL instead," how would you respond?
59. You used AI coding assistants (per your ai-tool-usage.md). Tell me about a decision you deliberately made yourself, without AI input, and why.
60. The problem said "p95 above ~3 seconds is a product-quality bug." Your p95 is 3,425ms — marginally over. Would you ship this? What would you do to get it under?
61. If a new tenant came onboard with a 500-column PostgreSQL schema that has non-English table names, what breaks first in your agent? Walk through the failure.
62. Your memo says the confidence gap between passing and failing cases is "small" (0.91 vs 0.83). A product manager asks: "Can we show a warning when the agent is unsure?" What do you tell them?
