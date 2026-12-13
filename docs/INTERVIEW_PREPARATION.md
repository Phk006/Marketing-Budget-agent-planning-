# AI Interview Preparation

## What the interview should demonstrate

Be prepared to explain the actual solution you submitted, the evidence it uses, the constraints it enforces, how you evaluated it, and what you would improve. Explain only features confirmed by your code and reports.

## 60-second project explanation

“I worked on HackerRank Orchestrate’s ‘Are the Campaigns Working?’ challenge. The task was to recommend how a marketing agency should allocate remaining advertising budgets across client campaigns, while improving each client's primary objective and protecting a secondary metric.

My approach, as recorded in my development history, was to build a Python-based solution and an evaluator for the 500 scored requests. The challenge requires the agent to use campaign briefs, delivery and outcome reports, eligibility scopes, ad limits, creative details, and comparison evidence, while respecting the reporting cutoff.

The development history records 37 out of 37 sample matches and a final evaluator result of 500 passes with zero failures. I would show the actual evaluation report and implementation when discussing those results. A key principle in the solution is that unsupported spending should remain unallocated rather than being forced into a recommendation.”

**Before using this script:** verify the reported test results in the committed reports and tailor the implementation description to the actual code.

## Practice questions

1. Walk through the architecture from a marketing request to the final output row.
2. How does the solution identify the correct campaign brief and eligible scopes for a case?
3. How are delivery, outcome, and secondary metric records joined and interpreted?
4. How does it prevent using evidence published after the request's `as_of` date?
5. How are budget conservation, scope eligibility, ad-specific limits, and secondary metric constraints enforced?
6. When should the system leave budget unallocated?
7. How does it distinguish a completed A/B test from a proposed future experiment?
8. How can creative inspection change an allocation recommendation?
9. What does the evaluator test beyond whether the CSV is syntactically valid?
10. What are the limitations and the next improvements?

## Answering accurately

- Do not claim to have used an LLM, agent framework, vector database, browser automation, or a specific algorithm unless the source code proves it.
- Do not claim that MCP was connected; the supplied history says its authentication status was not conclusively verified.
- Quote “37/37” and “500 PASS, 0 FAIL” only after checking the actual evaluation artifacts.
- Do not claim the submission was accepted unless HackerRank confirms it.
- The supplied session history does not contain the actual interview. Record the real questions and answers after the interview; do not fabricate them.

## Evidence to keep ready

- `code/main.py` and supporting modules.
- `code/evaluator.py`.
- `evaluation/evaluation.md` and `evaluation/usage_report.md`.
- The generated `output.csv`.
- The challenge's sample inputs and worked output.
- `log.txt` and exported agent traces, where permitted.
