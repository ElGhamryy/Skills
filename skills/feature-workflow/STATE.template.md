# Workflow state — <JIRA-KEY>

Stage: <n · name> · Phase: <n of m | —> · Step: <implement | QA | review | —> · Round: <n of 3 | —>
Next: <the one thing to do next>

## Intake
- Request:
- Jira · Figma:
- Refactor · Docs:
- Feature root:
- Branch · Base branch:

## Plan
- Plan: `.workflow/WORKFLOW_PLAN.md`
- TEST_CASES.md:
- Seams:
- Slices (✅ green):
- Mocking level:
- Phases: <phase — slices — TC ids>
- Parallel: <phase groups that can run in parallel, and why | none parallel>
- QA classification: <table from run-test-cases Steps 0–1>

## Commits
- <phase — hash — date>

## Temporary files outside `.workflow/` (removed at Finish)
Run files live in `<feature-root>/.workflow/`, which `.git/info/exclude` keeps out of git. List here only what the run creates elsewhere.

| Path or thing | Why it exists | Remove when | Done |
|---|---|---|---|
| `<dev server / worktree / scratch build / launch.json entry>` | | Finish | |

## Reports
- Final report: <path>
- Before/after report: <path | not needed>
- Behaviour log: <`.workflow/CHANGE_LOG.md` | none>

## Reviews
- <phase>: A <n> · B <n> · both <n> → proven <n> · code-proven <n> · dropped <n>

## Findings
| ID | From (A, B, both, QA, test) | Severity | File:line | Proof (proven / code-proven / dropped) | Status |
|---|---|---|---|---|---|

## Deferred (not findings)
Things the user said to leave alone (in grilling, or by rejecting a finding). Nobody fixes or re-raises them.
- <item — why — from grilling | rejected finding ID — YYYY-MM-DD>

## Approved fixes
- <file:line — change — approved YYYY-MM-DD>
