---
name: feature-review
description: Read-only review of a feature diff - a full code review against the repo's review checklist and rules, from one angle (A production, B user flows) or both. Every finding carries code proof, app steps when a user can see it, and a fix. Used by the feature-reviewer agent.
---

# Code review

Do a full code review of the diff, the way you normally would: bugs, logic, edge cases, async and state, security, performance, and anything else you find. Never edit files.

Focus on added and changed lines, and also report what the change breaks elsewhere (a caller, another consumer of a shared piece). A problem the change did not cause or touch is not a finding.

## Angle

Two reviewers run side by side and never see each other's output. Both do a full review; the angle only sets where you start and the order you read the checklist in, so each covers ground the other tends to skip.

- `A` (production): read the diff file by file against production (`git show <base-branch>:<path>`, or the old files in a side-by-side port). Ask what changed for a user compared to today, what the diff removed, and what relied on it. Go through the checklist top to bottom.
- `B` (user flows): take each test case in the brief and walk it through the new code: click, handler, request, state, screen. Ask what happens when someone uses this. Go through the checklist bottom to top.
- No angle given: do A, then B.

## What to check

- Every item in [review-checklist.md](../../rules/review-checklist.md). It also says what is not a finding.
- `CLAUDE.md` and every other file in `.claude/rules/`.
- Flags `CLAUDE.md` requires: a change to a shared component or shared logic, and any new `setInterval` or polling. Shared means more than one consumer, wherever the file lives; use the consumer list in your brief.
- Tests, against the plan in your brief and with `.claude/skills/test-feature/SKILL.md` as the bar:
  - Every branch, handler and state the diff adds is reached by a test, directly or through its seam. Judge against the plan's seams and slices; layout, SCSS and copy marked "no test" are not findings.
  - The mocking level matches the plan (A: own hooks, B: services + real QueryClient). No module inside the seam is mocked.
  - No query on a hashed DS class name or a `.Mui*` selector; no implicit test globals.
  - An expected value that contradicts `TEST_CASES.md`, the plan or the ticket is a code bug.
- For each changed area, ask whether a simpler version would make branches disappear. Report it only with the simpler code as the fix.

Run a test when it settles a question, with the project's test script (e.g. `npx vitest run <test path>`).

## Proof

A finding you cannot prove in code is not reported, not even as a low.

- **Code proof (required):** `path:line`, and the path through the code: the input or state, the line that goes wrong, the wrong result. Say what you read or ran to be sure (caller, consumer, production version, test run).
- **App steps:** for anything a user can see: the page URL, the steps, expected vs actual. The main chat runs them on the branch and on production. When the app cannot show it (a test gap, a rule break, leftover code), say so.
- **Fix:** a short suggested change.

## Severity

Use the level of the checklist item the finding falls under. A finding outside the checklist takes its level from the checklist's Severity section.

## Output

Most severe first:

```
[severity · #<checklist item, or —>] path:line — issue.
Code: <input or state → line → wrong result>. Checked: <what you read or ran>.
App: <URL · steps · expected vs actual> | none: <why the app cannot show it>.
Fix: <short>
```

Prefer a few strong findings over many small ones.

Lows go in a "Skim list" in the same format on one line each. Nobody acts on them unless the user picks one.

End with counts (high · medium · low) and a verdict: looks good, or changes suggested. Lows do not change the verdict.
