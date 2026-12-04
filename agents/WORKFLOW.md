# Feature workflow

One chat per phase by default; at each handoff you choose to continue in the same chat or start a new one. The main session does the work itself, using the skills below. Agents: `feature-reviewer` in each phase's review and the final check, and read-only Explore agents for the Plan stage's impact sweep on multi-area features.

| Chat | Stages | Skill(s) | Agents |
|---|---|---|---|
| Plan | Intake, Plan | implement-feature (explore), generate-test-cases, grilling (global, `~/.claude/skills/`) | read-only Explore agents for the impact sweep, when the feature spans more than ~3 areas or a shared component |
| One per phase | Implement test first, Browser QA, commit, Review | test-feature, implement-feature, run-test-cases, feature-review (inside the agents) | 2 reviewers (A production, B user flows) + a re-check after source fixes |
| Final check | Browser QA of all cases, Review of the whole feature | run-test-cases, feature-review (inside the agents) | same as a phase |
| Finish | Docs (optional), Finish | document-feature, diagram-design | none |

The steps for each stage live in `.claude/skills/feature-workflow/SKILL.md`.

## Stages

You are stopped only to decide something: the Intake questions (one message), grilling rounds, plan approval, each commit, each fix round (before any fix is written, and after), a test changed after red, the QA setup and which failures to fix, Finish (one message), and at each handoff, where to continue (same chat or new). Other step ends are a short progress note; interrupt any time. Every stage ends with a handoff prompt, to paste into a new chat if you pick one.

1. **Intake** (Plan chat): your request, Jira key, Figma links, feature folder, base branch, docs.
2. **Plan** (Plan chat): test cases, grilling, then the plan. You approve the plan and `TEST_CASES.md` together.
3. **Phase** (one chat per phase), in this order:
   - **Implement, test first:** the failing tests for all the phase's slices, a checksum of those tests, then the code that passes them, its checks, a revert check on every guard the phase added, and a self-check against the review checklist. A test file that changed after red is shown to you before anything goes on.
   - **Browser QA** of the phase's test cases, with the request traps. You pick which cases to run and which failures to fix.
   - **Commit** and push, on your yes.
   - **Review** of the phase's diff: the chat lists every shared piece (more than one consumer, wherever it lives), then two fresh reviewers run in parallel, each a full review against `.claude/rules/review-checklist.md` from its own angle (A against production, B through the user flows). Every finding needs code proof and a fix; the chat proves it on the app (branch vs production) or by a revert run, and drops what it cannot prove. You approve which to fix; the chat fixes. Source fixes are rerun in the browser and re-checked by a fresh reviewer. Fixes get their own commit.
4. **Final check** (own chat): browser QA of all test cases, then a review of the whole feature against the branch's base. Same rules as in a phase.
5. **Docs** (Finish chat): optional.
6. **Finish** (Finish chat): final report (always) and before/after architecture report (refactors), both as Markdown files in `<feature-root>/.workflow/`; cleanup (TEST_CASES.md made a clean baseline, a check that no run file is in the branch, servers and scratch removed); summary, changelog row, PR summary, and whether to delete `.workflow/` now or after the merge. Any git step waits for your say-so.

Run files: everything the workflow makes for its own run (state, plan, behaviour log, test results, QA evidence, reports) lives in `<feature-root>/.workflow/`, which `.git/info/exclude` keeps out of git. The only workflow file that is committed is `TEST_CASES.md`, the feature's behaviour baseline. Every commit is checked for run files before it is made.

Behaviour log: every change a user could notice against production gets a row in `<feature-root>/.workflow/CHANGE_LOG.md`. Rows that end up matching production are deleted.

## Feedback loop (QA and review steps)

Review findings, failing tests and browser QA failures are handled in rounds, the same way in a phase and in the final check.

| Finding | Fix | Then |
|---|---|---|
| A test fails because the source looks wrong | source | rerun the test |
| A test is weak or wrong | test | rerun the test |
| Proven review finding you approve, test | test | revert check shows the test now goes red |
| Proven review finding you approve, code | code | rerun affected tests and test cases in the browser, fresh reviewer re-checks the changed lines |
| QA failure you pick, logic bug at a seam | failing unit test first, then source | rerun the test, rerun the case |
| QA failure you pick, CSS, layout or copy | source | rerun the case |

Rules:
- Order inside a round: fix code first, then tests, then re-review.
- No fix is written without your approval. Before any code or test changes, the chat shows every finding of the round with its suggested fix in one message, and waits. You approve, reject or change each one.
- Review findings reach you only when proven on the app or by a revert run, or code-proven when the app cannot show them (marked so, with the reason). Agreement between reviewers proves nothing on its own. Low findings are a skim list; nobody acts on them unless you pick one.
- After each round's fixes (review, QA, or ones you asked for), the chat shows every change in one message (file:line, before/after) and waits for one approval of the round before re-testing, re-reviewing, or moving on. You can reject single fixes.
- Max 3 rounds. After that the chat stops and shows what is still open. You decide.
- Tests are never weakened or skipped to get green. A disputed test goes to you.
- The loop ends when tests pass and no finding you approved is still open, or you say stop.

## Needs before QA

- Jira and Figma MCP connected (Figma needs authorizing).
- Dev server running, and you logged in to the browser QA uses (in-app pane by default; Chrome DevTools MCP for saved screenshots).

## Use it

In any chat in this project, say "use my feature workflow" and describe the feature. The `feature-workflow` skill makes the main session follow its steps. This is the only way to start it.

Next chat: paste the handoff prompt the last chat gave you. It reads `<feature-root>/.workflow/WORKFLOW_STATE.md` and picks up from its Next line.

Run the reviewer alone: ask in a normal session, e.g. "use the feature-reviewer agent with angle A on my current diff" (no angle: it does both).

Not available in git worktrees if your project gitignores `.claude/`.

## Change it

Edit a skill to change its rules. Edit `.claude/agents/feature-reviewer.md` for the reviewer's brief or tools. Edit `.claude/skills/feature-workflow/SKILL.md` for the stages, and this file for the feedback loop.

## Delete it

Remove the whole workflow:

```bash
rm -r .claude/agents/feature-reviewer.md .claude/agents/WORKFLOW.md .claude/skills/feature-workflow
```

The other skills stay untouched.
