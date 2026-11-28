---
name: feature-qa
description: Answer QA questions and triage bug reports about an existing feature fast and with evidence — reads the feature brief (docs/features/<CR-id>.md), re-checks the claim against the current Go code, SQL and Lambda jobs, classifies the issue (bug vs as-specified vs spec gap vs data/environment), drafts a reply QA can read, and records the answer back into the brief's FAQ. Use whenever QA or a teammate asks how a feature behaves, reports a bug or an unexpected result, or asks "เคสนี้ถูกไหม", "ทำไมถึงเป็นแบบนี้", "QA ถามว่า…", "เจอบัค…", even if no CR id or brief is mentioned.
---

# Feature QA

QA asks "is this right?" and the honest answer has two parts: what the feature is *supposed* to do (the spec and the decisions in the brief) and what it *actually* does (the code today). This skill answers both quickly, shows the evidence, and keeps the brief growing so the next question is faster.

The brief is a map, not the truth. Code changes after the brief is written, so every answer is checked against the current code before it is given.

## 1. Find the feature
- If the question names a CR id, open `docs/features/<CR-id>.md` (or the folder named in the repo's CLAUDE.md).
- Otherwise, search the briefs for the screen, API, table, job or field QA mentions (`grep -ril "<keyword>" docs/features/`). If several match, say which you picked and why.
- No brief at all: answer from the code (step 3), then offer to create one with `feature-brief`.

## 2. Check for staleness
Read `Verified at: <sha>` in the brief header, and list what changed since then in the files the brief cites:
```bash
git log --oneline <sha>..HEAD -- <files cited in the brief>
```
Any rule whose code changed since then is unverified until you re-read it. Mention this in the answer if it matters.

## 3. Answer from evidence
1. Restate the question as a concrete case: the input or data, the action, what QA expected, and what QA saw. If something needed to pin the case down is missing (environment, record id, time, user role), ask for exactly that, in one message.
2. Find the rule or edge case in the brief that covers it. Then **read the current code** at the cited `file:line` and trace the case through it: entry point → checks → SQL → response or side effect. For jobs, include the trigger, the schedule in UTC, and retry behavior. `../feature-brief/references/go-mysql-lambda.md` lists the usual suspects: NULL vs zero values, UTC in Lambda, collation, `RowsAffected`, at-least-once delivery.
3. If a test covers the case, run it (`go test ./pkg/... -run TestName`) or cite it. If none does, say so.
4. For a component changed by several CRs, also say **which behavior QA is seeing**: the old behavior (an E-rule that stayed unchanged), a CR's change (which CR, and which row of its change table), or neither. "This has always worked this way" and "this changed in CR-1234" are the most useful answers QA can get. If the brief shows a rule marked unchanged that did change, that is a BUG introduced by that CR. Run `git log -L` or `git blame` on the lines to find when it changed.
5. Classify the outcome:

| Verdict | Meaning | Next step |
|---|---|---|
| `BUG` | Code differs from the spec or a recorded decision | Propose a failing test that reproduces it first. Fix only if the user asks |
| `AS-SPECIFIED` | Code does what the spec/decision says; QA expected something else | QA's expectation goes to whoever owns the spec (DBA/PO). The code is correct as built |
| `SPEC-GAP` | The spec is silent and the code made a choice | Name the choice and where it lives, then ask the owner to confirm or change it |
| `DATA/ENV` | The behavior comes from data, config, deployment, timing or retries, not the logic | Point at the exact data or config, e.g. a NULL email, a flag value, an old deployed version, a duplicate SQS delivery |
| `CANNOT-TELL` | Not enough to decide | List exactly what would decide it (a log line, a row, the deployed version) |

Investigate read-only: no writes to any database, no changes to AWS resources, no deploys. Read logs or data only in the environment the user allows, and say which one it was.

## 4. Reply
Give two parts:
- **For QA** (copy-pasteable, in the team's language, Thai by default, no jargon): the verdict, the behavior in one or two sentences, and for a BUG, the steps to reproduce and the expected result.
- **For the developer**: the trace with `file:line`, the spec line or decision it rests on, the test (and whether it ran), and any staleness found in step 2.

## 5. Grow the brief
Add a row to the brief's **QA FAQ**: date, the question as QA asked it, the short answer, the evidence, and the commit you verified at. Then:
- If the answer revealed an edge case, add it to **Edge cases**.
- If a rule's status changed (for example a BUG found in a MATCH rule), update the rules table.
- If the spec owner later decides a SPEC-GAP, record the answer under **Decisions**.

Tell the user the brief was updated, so it goes into the next commit. If the repo has no brief yet, ask before creating one.
