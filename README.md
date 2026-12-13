# Marketing Budget Allocation Agent

An evidence-driven solution for HackerRank Orchestrate — December 2026.

**Challenge:** [Are the Campaigns Working?](https://www.hackerrank.com/contests/hackerrank-orchestrate-december26/challenges/are-the-campaigns-working)  
**Original challenge repository:** [interviewstreet/hackerrank-orchestrate-december26](https://github.com/interviewstreet/hackerrank-orchestrate-december26)

## Project goal

Build an agent that recommends which client ads to fund, where to run them, and how to split the remaining budget. Recommendations must follow each client's primary objective, protect its secondary metric limit, and rely only on evidence available by the request's `as_of` date.

The solution should explain its decisions, support creative recommendations and A/B comparisons where relevant, and leave unsupported spend unallocated.

## Challenge scope

- 30 client campaigns and 500 scored marketing requests.
- Campaign briefs, delivery and outcome reports, secondary metrics, ad limits, case scopes, creative assets, completed A/B tests, and selected video-segment metrics.
- One output record per scored request in `output.csv`.
- A full evaluator covering evidence retrieval, reasoning, and decision/constraint compliance.

See:
- [Challenge overview](docs/CHALLENGE_OVERVIEW.md)
- [Development history](docs/DEVELOPMENT_HISTORY.md)
- [Interview preparation](docs/INTERVIEW_PREPARATION.md)

## Reported development progress

The development-session history supplied for this repository reports:
- `code/main.py` implemented.
- 37/37 sample cases matched the published sample plans.
- 500 scored requests generated in `output.csv`.
- Evaluator result: 500 PASS, 0 FAIL.
- `evaluation/evaluation.md`, `evaluation/usage_report.md`, and `code/README.md` prepared.
- `code.zip`, `agent-trace.zip`, and `chat_transcript.zip` created and ZIP integrity checks passed.

**Verification note:** These are results recorded in the supplied session history. The implementation files, reports, CSV, and archives have not yet been copied into or independently inspected in this GitHub repository. Do not treat the reported results as independently verified until those artifacts are added and checked.

## Expected repository contents

The challenge submission requires:
- `code.zip` — runnable agent, evaluator, dependencies, prompts, README, scored traces, and evaluation reports.
- `output.csv` — generated campaign plans for all 500 scored requests.
- `chat_transcript.zip` — `log.txt` and `agent-trace.zip`.

See the original [submission instructions](https://github.com/interviewstreet/hackerrank-orchestrate-december26/blob/main/SUBMISSION.md).

## Local development environment

The supplied session history identifies the development environment as Windows 11, VS Code, PowerShell, Python, and Codex CLI 0.177.3.

## Important

Do not commit API keys, access tokens, credentials, private keys, or local `.env` files. Check the challenge's rules and submission instructions before publishing datasets, generated outputs, or trace archives.
