# Challenge Overview — Are the Campaigns Working?

## Problem

A marketing agency must decide how to spend remaining campaign budgets across 30 client campaigns. Each client has a fixed budget, a primary outcome to improve, and a secondary metric limit to protect. Ads may have multiple copy, image, or video variants, and reporting data may arrive late.

The task is to build an agent that recommends which ads to fund, where to run them, and how much to allocate. It may also recommend creative edits or future tests. Unsupported spending must remain unallocated, with an explanation of what evidence would change the plan.

## Required agent capabilities

1. Retrieve the relevant client campaign brief.
2. Query performance evidence for the requested case and eligible scopes.
3. Inspect ad catalog and creative details when those details could affect the decision.
4. Compare delivery dimensions such as country, region, language, age band, platform, placement, date, and device.
5. Compare creative elements such as headline, offer, call to action, image content, video opening, or audio.
6. Use completed A/B test results when available. If evidence is insufficient, propose a future test and state what changes, what stays fixed, and what result would change the decision.
7. Respect the request's `as_of` cutoff. Do not use evidence published after the decision date.
8. Respect eligibility, scope caps, ad-specific limits, the total budget, and the secondary metric limit.
9. Explain the decision with evidence references.
10. Leave unsupported budget unallocated rather than forcing spend.

## Dataset map

| Dataset | Purpose |
|---|---|
| `marketing_requests.csv` | 500 scored requests |
| `sample_marketing_requests.csv` | 37 sample requests |
| `sample_output.csv` | Worked sample plans |
| `campaign_briefs/` | Client goals, audiences, qualifying outcomes, budgets, deadlines |
| `case_scopes.sqlite` | Eligible client/peer markets, audiences, placements, and scope limits |
| `ad_limits.sqlite` | Ad-specific spend or fulfillment limits |
| `ads.sqlite` and `media/` | Ad catalog and creative assets |
| `delivery_report.sqlite` | Delivery, impressions, engagement, and spend |
| `outcome_reports.sqlite` | Funnel and qualifying outcome snapshots |
| `secondary_reports.sqlite` | Secondary metric counts, denominators, and review windows |
| `ab_tests.sqlite` | Completed comparison designs and assigned deliveries |
| `video_segment_metrics.sqlite` | Video segment timestamps and engagement |

## Output contract

The root-level `output.csv` must contain exactly these columns, in this order:

```text
case_id,allocations_json,unallocated_budget_usd,decision_metrics_json,creative_recommendations_json,comparisons_json,evidence_refs_json,rationale
```

There must be one data row for each of the 500 scored requests. Each `*_json` field must contain a JSON array of objects; use `[]` when empty. Use JSON `null` for pending/undefined values and numeric `0` for confirmed measured zeros. The file must use UTF-8, LF line endings, and compact single-line JSON values.

## Evaluation dimensions

- **Evidence:** Correct brief, scope, reports, creatives, and reporting cutoff.
- **Reasoning:** Correct metric calculations, supported creative claims, valid completed-test interpretation, and feasible proposed tests.
- **Decision:** Client objective alignment, eligibility, budget conservation, spend caps, and secondary metric compliance.

## Source

This overview is a concise restatement of the official challenge materials. Consult the original [problem statement](https://github.com/interviewstreet/hackerrank-orchestrate-december26/blob/main/problem_statement.md), [README](https://github.com/interviewstreet/hackerrank-orchestrate-december26/blob/main/README.md), and [submission guide](https://github.com/interviewstreet/hackerrank-orchestrate-december26/blob/main/SUBMISSION.md) for the complete contract.
