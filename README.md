<!-- Animated project header -->
<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=24&duration=2800&pause=900&color=38BDF8&center=true&vCenter=true&width=760&lines=Marketing+Budget+Allocation+Agent;Evidence-driven+campaign+planning;Deterministic+decisions.+Traceable+reasons." alt="Animated project title" />

<br/>

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![HackerRank](https://img.shields.io/badge/HackerRank-Orchestrate%20Dec%202026-00EA64?logo=hackerrank&logoColor=black)](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working)
[![Approach](https://img.shields.io/badge/Approach-Deterministic-7C3AED)](#design-principles)
[![Docs](https://img.shields.io/badge/Docs-Architecture%20%26%20Interview-0EA5E9)](docs/ARCHITECTURE_AND_LIMITATIONS.md)

**An evidence-driven approach to deciding where the next advertising dollar should go.**

</div>

---

## The problem

Marketing teams need to allocate remaining budgets across campaigns with different objectives, delivery histories, and constraints. The highest-click ad is not necessarily the ad producing the best business outcome.

This project was created for HackerRank Orchestrate's **“Are the Campaigns Working?”** challenge. The task is to recommend which ads to fund, where to run them, how to split budgets, and when to leave spend unallocated.

**Challenge:** [Are the Campaigns Working?](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working)  
**Original challenge repository:** [interviewstreet/hackerrank-orchestrate-december26](https://github.com/interviewstreet/hackerrank-orchestrate-december26)

## What the solution is expected to reason about

- Client objectives: improve a primary outcome while protecting a secondary metric.
- Evidence: campaign briefs, delivery reports, outcome reports, secondary metrics, creative assets, and completed comparisons.
- Eligibility: allowed markets, audiences, placements, scope caps, and ad-specific limits.
- Time: only evidence available by the request's as_of cutoff should inform that decision.
- Explainability: each recommendation should have a rationale and supporting evidence references.
- Restraint: unsupported spend can remain unallocated instead of being forced into an ad.

## Decision pipeline

```mermaid
flowchart TD
    A[Marketing request] --> B[Resolve campaign and scope]
    B --> C[Retrieve briefs and evidence]
    C --> D[Validate dates, status and eligibility]
    D --> E[Evaluate primary and secondary metrics]
    E --> F[Rank eligible funding options]
    F --> G[Apply budget and spend constraints]
    G --> H[Build rationale and evidence references]
    H --> I[Validate output contract]
    I --> J[Write output.csv row]
```

> This diagram describes the challenge workflow and intended reasoning stages. It is not a claim that every stage is implemented as a separate module in the current source tree.

## Design principles

1. **Deterministic decisions.** The development history describes the agent as deterministic, with no LLM calls in the allocation path. Verify the current source before relying on implementation-specific details.
2. **Evidence before confidence.** Pending or unavailable outcomes must not be silently treated as confirmed zero.
3. **Constraints are hard boundaries.** Budget, eligibility, ad limits, and secondary metric limits must be respected.
4. **Explain the decision.** A funded or unfunded recommendation should state the relevant evidence and constraint.
5. **Be honest about uncertainty.** Missing evidence means uncertainty, not proof of poor performance.

## Output contract

The challenge requires one row per scored request with these columns:

```text
case_id,allocations_json,unallocated_budget_usd,decision_metrics_json,creative_recommendations_json,comparisons_json,evidence_refs_json,rationale
```

Each *_json cell is an array of objects. The output contract distinguishes pending values (null) from confirmed zero (0).

## Documentation

| Document | What it covers |
| --- | --- |
| [Challenge overview](docs/CHALLENGE_OVERVIEW.md) | Problem, dataset, and required output |
| [Architecture, trade-offs & limitations](docs/ARCHITECTURE_AND_LIMITATIONS.md) | End-to-end flow, greedy allocation trade-off, evidence handling, and known gaps |
| [Interview preparation](docs/INTERVIEW_PREPARATION.md) | Questions to prepare for and accuracy guardrails |
| [Development history](docs/DEVELOPMENT_HISTORY.md) | User-supplied development handover and verification status |
| [Submission instructions](SUBMISSION.md) | Required submission artifacts and packaging checks |
| [Agent trace instructions](agent_trace_instructions.md) | How to collect and review coding-agent traces |

## Development status and verification

The development history supplied for this repository records a 37/37 sample match and a 500 PASS / 0 FAIL evaluator result. **Those figures are historical, user-supplied claims, not independently verified by the files currently present in this GitHub repository.** The implementation, evaluator reports, generated CSV, and submission archives were not available for this repository inspection.

Do not treat those reported results as verified until the corresponding artifacts are committed and reviewed.

## Repository hygiene

- Do not commit API keys, access tokens, credentials, private keys, or local .env files.
- Keep generated submission files and private agent traces out of version control unless the challenge explicitly requires publication.
- Review challenge rules before publishing datasets, outputs, or traces.

---

<div align="center">

**Built as a practical exercise in evidence-based decision systems.**

<sub>Animated heading powered by <a href="https://github.com/DenverCoder1/readme-typing-svg">readme-typing-svg</a>. The animation is decorative; the project remains usable if the external animation service is unavailable.</sub>

</div>
