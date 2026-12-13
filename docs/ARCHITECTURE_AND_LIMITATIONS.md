# Architecture, Trade-offs & Known Limitations

> **Accuracy note:** This document combines the official challenge contract with the development history supplied for this repository. The implementation source files were not present in the repository during this documentation update. This is an architecture and design note—not a code audit. Statements about actual control flow must be confirmed against source before being presented as implementation facts.

## 1. End-to-end decision flow

The challenge asks for one campaign plan per marketing request. At a conceptual level, a complete run has these stages:

1. **Read the request.** Identify the case, campaign, requested budget, and as_of cutoff.
2. **Resolve context.** Locate the client brief, eligible scopes, ads, delivery records, outcomes, secondary reports, creative assets, and completed comparisons.
3. **Apply evidence-time rules.** Exclude evidence published after the request cutoff. Keep pending or unavailable outcomes distinct from confirmed zero values.
4. **Evaluate options.** Calculate the primary metric and check the secondary metric against its limit. Confirm eligibility for the requested market, audience, and placement.
5. **Allocate within constraints.** Select funding options without exceeding the total budget, scope limits, or ad-specific limits. Unsupported spend may remain unallocated.
6. **Explain the result.** Record the rationale, decision metrics, evidence references, creative recommendations, and completed or proposed comparisons.
7. **Serialize and validate.** Produce the exact output columns and one row for the request, with JSON-array values in the required fields.

The challenge output contract is:

```text
case_id,allocations_json,unallocated_budget_usd,decision_metrics_json,creative_recommendations_json,comparisons_json,evidence_refs_json,rationale
```

## 2. Deterministic design

The development history says the allocation agent is deterministic and makes no LLM calls. The intended benefit is reproducibility: the same structured inputs and rules should produce the same result. That makes decisions easier to test, explain, and audit.

Determinism does not guarantee that every free-form brief has been understood. If the implementation relies on known structured fields or a limited set of text patterns, unfamiliar wording may be missed. Do not claim complete natural-language understanding without tests demonstrating it.

## 3. Greedy allocation: useful, but not globally optimal in general

A greedy allocator makes a locally preferred choice at each step, often by ranking eligible options and considering the highest-ranked candidate first. This can be straightforward to explain and implement.

However, greedy selection is **not generally equivalent to global optimisation**. For example, with a budget of $100:

| Option | Cost | Illustrative value |
| --- | ---: | ---: |
| A | $60 | 70 |
| B | $50 | 65 |
| C | $50 | 65 |

Choosing A first produces value 70 and leaves $40. Choosing B and C together costs $100 and produces value 130. This demonstrates why a ranking-first greedy approach can miss a better combination.

The exact behavior of this repository's allocator—especially whether it continues to later candidates after one cannot be funded—must be established by inspecting its allocation loop. Do not describe that control flow from this example alone.

Possible future approaches:
- A knapsack or integer-programming formulation when costs and values can be represented consistently.
- A hybrid approach that preserves deterministic constraint validation while comparing combinations.
- Adversarial tests for cases where one large option crowds out several smaller options.

Any optimisation objective must reflect the challenge's actual primary metric and secondary constraints, not an arbitrary proxy value.

## 4. Evidence status and cutoff handling

The challenge materials distinguish pending or unavailable values (null) from confirmed measured zero (0). These states must not be conflated:

- **Confirmed zero:** a measurement exists and the measured count is zero.
- **Pending or unavailable:** the measurement is not yet available or cannot be established.
- **Post-cutoff evidence:** a record published after as_of must not be used to justify the historical decision.

Using only evidence available by the cutoff reduces look-ahead bias. It can also make the system more conservative: some budget may remain unallocated until reliable outcomes are available.

## 5. Unfunded does not mean underperforming

An ad can receive no additional funding for different reasons:

- **Cap or eligibility constraint:** the option cannot receive more spend under a defined limit.
- **Insufficient evidence:** the system cannot reliably assess the option.
- **Relative prioritisation:** the option is eligible and supported, but another option is a better use of the remaining budget.

These explanations carry different meanings. A cap is evidence of a binding constraint. Missing evidence is uncertainty, not evidence of poor performance. Relative prioritisation does not imply that the unfunded ad is bad.

The exact reason labels and precedence rules used by the implementation should be verified in source code before being documented as existing behavior.

## 6. Testing recommendations

A robust test suite should include:

- **Budget conservation:** allocated spend never exceeds the request budget.
- **Cap enforcement:** no allocation exceeds a scope or ad-specific limit.
- **Eligibility:** no spend goes to an ineligible market, audience, or placement.
- **Cutoff correctness:** post-as_of evidence cannot affect the decision.
- **Null versus zero:** pending outcomes are not interpreted as confirmed zero.
- **Greedy counterexamples:** a large first choice can be worse than a feasible pair of smaller choices.
- **Loop continuation:** a skipped or blocked candidate does not accidentally terminate evaluation of all later candidates unless intentional.
- **Free-form brief robustness:** paraphrased and ambiguous constraints are detected, surfaced, or routed for review.
- **Output integrity:** one valid row per request, exact column order, valid JSON arrays, UTF-8, and LF line endings.

## 7. Known limitations to discuss honestly

Based on the interview discussion and supplied development history, treat these as design risks unless source and test evidence show they have been addressed:

1. A deterministic parser may miss constraints phrased in unfamiliar free-form language.
2. A greedy allocator may miss a globally better combination of smaller options.
3. The audit may not detect a constraint that the parser never extracted.
4. The precise behavior after a candidate is skipped or blocked needs source-level verification.
5. Reported evaluation totals should be backed by committed reports and reproducible commands.

## 8. Suggested next improvements

1. Add paraphrase and adversarial tests for brief constraints.
2. Track which constraints were extracted, enforced, and left unresolved.
3. Fail safely or request human review when a material constraint is ambiguous.
4. Compare greedy output against a small exact optimiser on bounded test cases.
5. Add regression tests for skip/continue behavior and cap-versus-evidence reason classification.
6. Commit a reproducible run guide and genuine evaluation artifacts, after checking challenge rules and redacting sensitive data.

## References

- [Official problem statement](https://github.com/interviewstreet/hackerrank-orchestrate-december26/blob/main/problem_statement.md)
- [Official submission guide](https://github.com/interviewstreet/hackerrank-orchestrate-december26/blob/main/SUBMISSION.md)
- [Challenge overview](CHALLENGE_OVERVIEW.md)
- [Interview preparation notes](INTERVIEW_PREPARATION.md)
