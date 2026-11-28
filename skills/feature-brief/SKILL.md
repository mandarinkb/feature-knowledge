---
name: feature-brief
description: Create or update a feature brief (docs/features/<name>.md) for a change request — rules extracted from the DBA/spec .md, each mapped to the Go code, SQL and Lambda jobs that implement it and the tests that cover it, plus edge cases, decisions and a QA FAQ — so the developer actually understands the feature and QA/bug questions can be answered fast later. Also handles changes to EXISTING APIs, jobs or libs — documents how the old code behaves first, builds a before→after change table, pins old behavior with characterization tests, and checks the diff against the table. Use when starting a CR from a spec file, before modifying an old endpoint/job/lib, after implementing, before opening an MR, or when the user says "สรุปงาน CR", "ทำ brief", "แก้ api เก่า", "ของเดิมทำงานยังไง", "อธิบายงานที่ทำให้ฟัง", even if they don't say "brief".
---

# Feature brief

A CR is usually implemented with AI help from a spec written by the DBA. Afterwards the developer often can't say what the code actually does, and every QA question turns into a new round of reading code. A brief fixes that. It is a short, evidence-backed record of the rules, where each one lives in the code, how it is tested, and what was decided along the way. It is committed with the code, so QA and teammates can read it too.

The brief is not a copy of the spec. The spec says what was asked for. The brief says what was built, with pointers, and where the two differ.

## Where things live

- Brief: under `docs/features/` in the work repo, unless the repo's CLAUDE.md names another folder ("feature briefs: <path>").
  - A **new feature** gets `docs/features/<CR-id>.md`.
  - A change to an **existing API, job or lib** goes in that component's brief, e.g. `docs/features/api-customer-notify.md`, `job-invoice-reminder.md` or `lib-pricing.md`. Each CR that touches it adds its own section and a changelog row, so knowledge about the old code accumulates in one place. Create the component brief the first time anyone changes it.
- Template: `templates/BRIEF_TEMPLATE.md`.
- Stack guide: `references/go-mysql-lambda.md`. Read it when mapping rules to code and listing edge cases. It covers where entry points, SQL and Lambda triggers hide, and the Go/MySQL/Lambda behaviors that produce most QA questions.

## Find the inputs

1. **CR id**: from the user, the branch name (`feature/CR-1234-...`), or the MR title. Ask if none of these has it.
2. **Spec**: the DBA's `.md` file the user points to, or one in the repo matching the CR id. Read all of it.
3. **Change**: `git diff <base>...HEAD` (base is usually `main` or `develop`; check `git merge-base`), plus `glab mr view` if the GitLab CLI is available. Before implementation there is no diff yet, which is mode A below.

## Choose the mode
- **A**: new feature, before implementing
- **B**: after implementing (A or C), or documenting a feature that already exists
- **C**: the CR changes code that already exists (an old endpoint, job or lib). Use C instead of A whenever the diff will touch existing behavior, even if the CR also adds new things.

## Mode A — before implementing (from the spec)

Use this when the user is about to start. It is the cheapest moment to find gaps.

1. Turn the spec into numbered rules (`R1`, `R2`, …). Each rule is one testable behavior in plain words: input/trigger → condition → outcome, including errors and data written. Quote the spec line each rule comes from.
2. List what the spec does not say but the code will have to decide: NULL or missing values, boundaries, duplicates and retries, permissions, timezone, existing data, ordering, and failure of external calls or jobs. These are **open questions**, not guesses.
3. Write the brief with the code and test columns empty and every rule's status set to `SPEC`.
4. **Stop and have the user read the rules and open questions.** This is the point where they get to know the feature. Apply their answers as decisions (with who decided and the date) before implementation starts.

## Mode C — changing existing code

The danger with old code is that the AI edits it before anyone, including the developer, knows what it did. So the order is: understand → agree on the delta → pin → change → check. **Do not edit production code until steps 1–2 have been reviewed by the user.**

1. **As-is: how it works today.** Trace the current behavior of the component the CR touches, from the entry point (route, Lambda trigger, or exported lib function) through validation, logic and SQL to the response and side effects, with `file:line` at each hop. Write the current behavior as numbered rules `E1, E2, …` (E = existing). Read the code. Don't infer from names. Note which rules existing tests cover, and the quirks you see: odd defaults, swallowed errors, NULL handling. A quirk is current behavior, not a bug to fix silently.
2. **Callers / blast radius.** List everyone who depends on this behavior:
   - for a lib or shared function: every caller in this repo (`grep -rn "pkg.Func(" --include=*.go`), and in sibling services if they are checked out nearby or the user can name them
   - for an API: the clients the user or the code knows about (frontend, other services, Lambdas calling it)
   - for a job: the tables it writes and who reads them
   For each caller, say whether the change affects it. Anything you can't check is an open question.
3. **Change table: before → after.** Put the DBA context side by side with the E-rules:

   | Rule | Before | After | Source |
   |---|---|---|---|
   | E3 | INACTIVE customers still get notified | not notified | spec §2 |
   | E1, E2, E4 | — | **unchanged** | — |
   | N1 (new) | — | write a row to `notify_skip` | spec §3 |

   Every E-rule appears in the table: either changed, or explicitly **unchanged**. The "unchanged" rows are as important as the changed ones, because they say what must not move. New behavior gets `N1, N2, …`. Spec items that conflict with the as-is behavior, or that are ambiguous about it, become open questions.
4. **Stop for review.** Show the user the as-is rules, the callers and the change table, and ask them to confirm or correct it. This is where they learn the old code, so keep it short and concrete. Record their corrections as decisions.
5. **Pin the old behavior.** For every E-rule in scope (changed, or unchanged but near the change) that has no test, write a characterization test that asserts the **current** behavior, and run it against the unmodified code. It must pass before any change. Keep these tests: they are the proof that "unchanged" really is unchanged.
6. **Make the change** (or let the implementation proceed) limited to the table's rows. Then run all tests:
   - tests for unchanged rules still pass without edits
   - the only tests that changed are those for changed rules, and each edit matches its table row
   - new rules have new tests
   Report any test that had to change outside the table. That is either scope creep or a missed row.
7. **Diff walkthrough.** Walk `git diff` against the table, row by row: where each change lives, with `file:line`. Any hunk that maps to no row gets flagged and explained, or reverted.
8. Write it into the component brief: the as-is rules (if this is the first brief for the component), a section for this CR with the change table, the callers, the tests, and `Verified at`. Then finish with mode B's status pass and the "Help the user own it" step.

## Mode B — after implementing (or for an existing feature)

1. Map every rule to code: the entry point (HTTP route, Lambda handler and its trigger, job), the function that enforces it (`file:line`), the SQL or migration it touches, and the test that covers it. Read the actual lines. Don't infer from names.
2. Set each rule's status:
   - `MATCH`: code does what the spec says, verified by reading or running it
   - `DIFFERS`: code does something else (say what, and whether it was decided)
   - `NOT-IMPLEMENTED`: spec asks for it, the code doesn't do it
   - `UNTESTED`: implemented, but no test covers it
   - `AMBIGUOUS`: the spec allows more than one reading, so record which one the code follows
3. Look for behavior the code has that the spec never mentions: extra validation, defaults, side effects, a Lambda retry. Add each one as a rule marked `NOT-IN-SPEC`.
4. Fill in edge cases from the stack guide that apply to this change, and record for each one what happens and where it is handled.
5. Record `Verified at: <commit sha>` in the header. That lets `feature-qa` tell later which parts may be stale.
6. If tests can run cheaply (`go test ./path/...`), run the ones you cite and record the result. Never claim a test passes without running it.

## Help the user own it

The brief only helps if the developer understands it, so close with two things in chat, not in the file:
1. **A walkthrough**: the request path for the main flow in 5–10 lines (endpoint or trigger → handler → service → SQL → response or side effect), with `file:line` at each hop.
   In mode C, show the walkthrough **before and after**: how the flow went, and where it now branches differently.
2. **Three to five check questions** about the riskiest rules and edge cases (in mode C, include at least one about an unchanged rule and one about a caller) ("If `customer_id` is missing on the SQS message, what happens?"). Ask them, and give the answers only after the user tries, or when they ask for them.

## Writing rules

- Keep it short enough to read in five minutes. Tables beat paragraphs.
- Every claim about the code has a `file:line`. Every claim about the spec quotes or points to the spec line.
- Write the summary and FAQ in the team's language (Thai by default), and keep identifiers in their original form.
- Don't paste production data, credentials or customer records from the spec or the DB into the brief. Use field names and made-up examples.
- Tell the user the brief belongs in the same MR as the code.
