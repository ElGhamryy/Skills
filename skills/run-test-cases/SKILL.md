---
name: run-test-cases
description: Execute the test cases in a TEST_CASES.md (produced by generate-test-cases) against the running app in a browser (the in-app browser pane by default), report Pass/Fail/Blocked in a results table, then offer to fix failed cases one at a time, confirming each fix with the user. Use after generate-test-cases, or when asked to "run the test cases", "execute TEST_CASES.md", "QA this ticket in the browser", or "fix the failing test cases".
---

# Run Test Cases

## Purpose

Take the `TEST_CASES.md` written by the `generate-test-cases` skill, run each case in a real browser, and produce:

1. A results table (in chat and in `.workflow/TEST_RESULTS.md`).
2. A guided, one-case-at-a-time fix loop for failures, where the user confirms every fix before moving on.

This skill verifies behavior. It never changes the meaning of a test case, and it never "fixes" the app to match a requirement that is marked `Needs confirmation`.

---

## Inputs

- `TEST_CASES.md` path. It lives in the feature folder (saved there by `generate-test-cases`). Resolve it in this order:
  1. Path given by the user.
  2. `find src -name TEST_CASES.md` filtered to the Jira key the user mentions, or to the folders changed on the current branch (`git diff --name-only <base-branch>...HEAD`).
  3. Repo-root `TEST_CASES.md` (legacy location).
  4. If several match or none, ask with `AskUserQuestion`.

  Below, `<feature>` means the folder holding that `TEST_CASES.md`.

- App base URL (default: ask; the dev server is usually the project's dev script, e.g. `npm run dev`).
- Optional scope: specific IDs (`TC-001, TC-020`), priority (`Critical/High only`), type (`Functional`, `Validation`, …), or "re-run failed only" (reads the previous `.workflow/TEST_RESULTS.md`).

If any of these is missing and has no safe default, ask once with `AskUserQuestion`, then proceed.

---

## Step 0 — Preflight

1. **Pick a browser.** Default: the in-app browser pane (`mcp__Claude_Browser__*`). Use Chrome DevTools MCP (`mcp__chrome-devtools__*`, load with `ToolSearch`) when a case needs what the pane lacks: saved screenshot files, perf traces, CSS cascade detail, throttling.
2. **App reachable?** Open the base URL and read the page. If it fails, ask the user to start the dev server (do not start long-running servers yourself unless asked).
3. **Authentication.** Never type passwords, tokens, or API keys. If the app shows a login screen, ask the user to log in in the browser you opened, then continue. For role-based cases (e.g. admin vs. viewer), ask the user to switch accounts when needed and batch cases by role to minimise switches.
4. **Parse `TEST_CASES.md`.** For each `### TC-XXX — <title>` block extract: ID, title, priority, type, source, preconditions, test data, steps, expected result, traceability. Also read the `Gaps / Needs Confirmation` section so related cases can be flagged.

---

## Step 1 — Classify every case before running

Assign each case one execution mode:

| Mode                      | Meaning                                                                                                            | Examples                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| **Auto**                  | Fully verifiable through the UI in the browser                                                                     | Dialog fields, button states, tooltips, validation, navigation, toasts, responsive layout |
| **Auto + Network**        | UI plus request/response assertions via `list_network_requests` / `get_network_request`                            | Correct payload sent, error response → error alert                                        |
| **Needs setup**           | Requires a state the user must provide (other role, disabled item, quota exhausted, in-progress job, second user) | Ask the user to prepare it, or mark Blocked                                               |
| **Manual / Out of reach** | Cannot be observed from the browser                                                                                | Email delivery, backend data overrides, quota deduction in DB, cron/socket timing         |

Show the classification as a short table and ask the user (via `AskUserQuestion`) whether to run all Auto cases now and which Needs-setup cases they can prepare.

---

## Step 2 — Execute

Run cases in this order: Critical → High → Medium → Low, grouped by precondition/role to avoid repeated setup.

Tool names below are Chrome DevTools MCP's. With the in-app pane use its matches: `navigate`, `read_page` / `find`, `computer`, `form_input`, `javascript_tool`, `read_console_messages`, `read_network_requests`, `resize_window`.

For each case:

1. **Arrange** — satisfy preconditions (navigate to the page, open the dialog, set the viewport with `resize_page`/`emulate` for responsive cases).
2. **Act** — follow the written steps exactly. Prefer `take_snapshot` to get element `uid`s, then `click` / `fill` / `fill_form` / `hover` / `press_key` / `drag`. Use `wait_for` on expected text instead of fixed sleeps.
3. **Assert** — check **every** bullet in _Expected Result_ individually:
   - Text/labels/states → `take_snapshot` (accessibility tree) or `evaluate_script` for computed state (disabled, aria attributes, position).
   - Toasts/alerts → `wait_for` the exact copy from the test case.
   - API behavior → `list_network_requests` + `get_network_request` (status, payload).
   - Always check `list_console_messages` for new errors during the case.
4. **Screenshot (Fail and Blocked only)** — take none for Pass or Manual cases unless the user asks for them. Before resetting, while the final state is still on screen, call `take_screenshot` with `filePath: <feature>/.workflow/test-results/TC-XXX.png`. Use the state that proves the result: the open dialog, toast, tooltip (hover first), or error. Add `fullPage: true` when the assertion is below the fold. For a visual assertion, also take an element shot with the element's `uid` and save it as `TC-XXX-element.png`. If a toast or tooltip disappears quickly, take the screenshot right after `wait_for` finds it. The in-app pane cannot save a file, so take Fail/Blocked screenshots with DevTools.
5. **Show it to the user right away** — after each case, before starting the next one, post a short case card in chat and send the image with `SendUserFile` (`display: "render"`, `status: "normal"`, caption = `TC-XXX — <status>`):
   ```md
   **TC-009 — Submit disabled until acknowledgment checked** · High · Validation
   Status: ❌ Fail
   Failing assertion: Submit is enabled before the checkbox is checked
   Screenshot: <feature>/.workflow/test-results/TC-009.png
   ```
6. **Evidence** — for Fail or Blocked, also record the failing assertion, the actual value, console errors, and failed requests.
7. **Reset** — close dialogs / return to a clean state so the next case is independent.

### Request traps

For every page or list the run touches, check the three traps in `.claude/rules/frontend-conventions.md` § Request traps:

- **Double requests:** count the requests each action sends (load, search, filter, sort, page, re-apply). Record the status codes before calling anything a double; a 401 then a retry is the token refresh.
- **Late answers:** delay one response, act again, release it late. The late answer must not replace the newer rows or pager.
- **Stale data:** go back to a visited page or filter, and force a failed load. Note which rows show.

When production has the same page, run the same checks there and compare. A difference is a `❌ Fail`.

### Status values

- `✅ Pass` — every expected-result bullet observed.
- `❌ Fail` — at least one expected-result bullet contradicted by the app.
- `⚠️ Blocked` — could not reach the precondition (setup missing, env down, permission).
- `🖐 Manual` — not verifiable in the browser; give the user a one-line manual check.
- `❓ Needs confirmation` — app behavior differs, but the case is tied to an open GAP, so the expectation itself is uncertain.

Never mark Pass on partial verification. If only some bullets were verifiable, mark Blocked and list what was not checked.

No mixed statuses. A visible defect in the area a case covers makes it `❌ Fail`, never "Pass with a problem"; describe the defect in Notes.

---

## Step 3 — Report

Print the summary table in chat and write `<feature>/.workflow/TEST_RESULTS.md` (local only, never committed):

```md
# Test Results — <Jira Key>: <Title>

- **Run date:** <YYYY-MM-DD HH:mm>
- **Base URL:** <url>
- **Branch:** <git branch>
- **Totals:** ✅ <n> · ❌ <n> · ⚠️ <n> · 🖐 <n> · ❓ <n>

| ID     | Title | Priority | Type        | Status    | Notes / Failing assertion              | Screenshot                        |
| ------ | ----- | -------- | ----------- | --------- | -------------------------------------- | --------------------------------- |
| TC-001 | ...   | High     | Functional  | ✅ Pass   |                                        | —                                 |
| TC-009 | ...   | High     | Validation  | ❌ Fail   | Submit enabled before checkbox checked | [TC-009](test-results/TC-009.png) |
| TC-047 | ...   | Medium   | Integration | 🖐 Manual | Verify email received for order <id>   | —                                 |

## Failures

### TC-009 — <title>

- **Expected:** <bullet from TEST_CASES.md>
- **Actual:** <what the app did>
- **Screenshot:** ![TC-009](test-results/TC-009.png)
- **Evidence:** console: <errors>, network: <request + status>
- **Suspected area:** <file/component if obvious>

## Blocked / Manual

- TC-XXX — <what is needed to run it>

## Request traps

| Area | Trap | Check | Branch | Production | Result |
| ---- | ---- | ----- | ------ | ---------- | ------ |
```

When re-running, update rows in place and append a `Fix log` section (see Step 4) instead of overwriting history.

---

## Step 4 — Fix loop (one case at a time, user-confirmed)

After the report, if there are `❌ Fail` cases, ask with `AskUserQuestion`:

> "N test cases failed. Start fixing them one by one?"
> Options: **Yes, start with highest priority** · **Let me pick which cases** · **No, stop here**

If the user agrees, loop over the selected failures in priority order. For **each** case:

1. **Diagnose** — find the root cause in the code (component, hook, translation key, API mapping). Decide which bucket it is in:
   - **App bug** → fix the code.
   - **Test case is wrong/outdated** (e.g. copy changed intentionally) → propose a `TEST_CASES.md` edit instead of a code change.
   - **Linked to a GAP / Needs confirmation** → do not change code; explain the conflict and ask the user which behavior is correct.
   - **Environment/data issue** → report it; no code change.
2. **Propose** — explain in 2–4 lines: root cause, the file(s) to change, and the intended fix. Follow `CLAUDE.md` and every file in `.claude/rules/`, with every new string translated in every supported language and no hardcoded values.
3. **Red first** — for an app bug in logic reachable at a seam (a page, a key component, a hook other files call), add a unit test in the feature's `tests/` that fails for the same reason, following `test-feature`. Run it and confirm it fails. Skip this for CSS, layout and copy bugs, and say so.
4. **Apply** — make the minimal change. Do not touch unrelated code.
5. **Verify** — read this fix's diff against `CLAUDE.md` and `.claude/rules/` and fix any break. Then rerun the red-first unit test (it must pass now), then reload the page and re-run **this** test case in the browser; save the new screenshot as `<feature>/.workflow/test-results/TC-XXX-after-fix.png` (keep the original `TC-XXX.png` as "before"). Also quickly re-run any already-passing cases that touch the same component, to catch regressions.
6. **Confirm with the user** — send the before and after screenshots together with `SendUserFile` (`display: "render"`, caption `TC-XXX — before / after fix`), show the diff summary (`git diff -- <files>`) and the re-run result, then ask with `AskUserQuestion`:
   - **Accept & next case** — mark the case `✅ Pass (fixed)` and move on.
   - **Revise** — the user explains what to change; iterate on the same case.
   - **Revert this fix** — restore only the files changed for this case (`git checkout -- <file>` only on files this fix created changes in and that had no prior uncommitted edits; otherwise undo the specific edit) and mark it `❌ Fail (fix reverted)`.
   - **Skip** — leave as Fail and move on.
   - **Stop** — end the loop.
7. **Log** — append to `<feature>/.workflow/TEST_RESULTS.md`:
   ```md
   ## Fix log

   | ID     | Root cause                         | Files changed               | Result            | User decision |
   | ------ | ---------------------------------- | --------------------------- | ----------------- | ------------- |
   | TC-009 | Submit not bound to checkbox state | EditOrderDialog.tsx         | ✅ Pass on re-run | Accepted      |
   ```

Never move to the next case without the user's decision on the current one. Never batch several fixes into one confirmation.

When the loop ends, print the updated results table and a one-line summary: fixed / skipped / reverted / still failing. Do not commit or push unless the user asks.

---

## Rules

- Do not modify Jira or Figma.
- Do not enter credentials or secrets; the user logs in.
- Ask before any action that consumes quota, sends notifications/emails, submits real requests, cancels real jobs, upgrades, or deletes data.
- Keep evidence files under `<feature>/.workflow/test-results/`. `.workflow/` is in `.git/info/exclude`, so they never reach git; if it is not, add it before saving the first file.

## Final response

1. Totals by status.
2. The results table (or a link to `.workflow/TEST_RESULTS.md` if > 30 rows, plus the failures table inline).
3. Fixed cases and files changed (if the fix loop ran).
4. Remaining Fail / Blocked / Manual items with the next action for each.
