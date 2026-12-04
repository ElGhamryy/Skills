---
name: generate-test-cases
description: Generate a traceable TEST_CASES.md from a Jira ticket and its linked Figma design. Use when asked to create, update, review, or expand QA test cases from Jira requirements, Figma UI/UX, acceptance criteria, or design states.
---

# Generate Test Cases

Turn a Jira ticket and its Figma design into `<feature-root>/TEST_CASES.md`, where every case traces back to its source.

## Sources

- **Jira** owns requirements: acceptance criteria, business rules, roles, permissions, API behaviour, success and error behaviour.
- **Figma** owns the UI: components, states (loading, empty, error, disabled, success), copy, validation display, dialogs, tooltips, paging/filter/sort, responsive variants. A Figma element proves intended UI, not backend behaviour.
- **Code** only when the user asks for regression coverage.

Never invent a requirement. If a source cannot be opened, say which one, continue with what you have, and mark the affected cases `Needs confirmation`. Inspect every Figma frame the ticket links. Never modify Jira or Figma.

## Steps

1. **Jira.** List each requirement with a stable id (`JIRA-REQ-001`, …) without changing its meaning.
2. **Figma.** List each meaningful element or state with a stable id (`FIGMA-UI-001`, …), with its frame name and node id.
3. **Coverage matrix.** Map requirements and design evidence to cases before writing them. Every acceptance criterion gets at least one case; every interactive Figma element is checked for coverage.
4. **Write the cases.** Cover only the categories that apply: functional, validation, negative, boundary, empty, loading, success, permission, navigation, responsive, accessibility, integration, regression. For every page or list that loads data, add request-trap cases from `.claude/rules/frontend-conventions.md` § Request traps: requests per action, a late answer, stale data. Source `Rule`.
5. **Conflicts.** Never choose silently:
   - Jira and Figma disagree → a `GAP` saying exactly what conflicts.
   - Figma shows an interaction Jira does not specify → test it, source `Figma`, backend behaviour `Needs confirmation`.
   - Jira states behaviour Figma does not show → test it, source `Jira`.

One strong case with several expected-result bullets beats several near-identical cases. Spend cases on critical flows, acceptance criteria, blocking validation, permissions, data loss and error recovery.

## Case rules

- **Format:** build the file from [templates/TEST_CASES.template.md](templates/TEST_CASES.template.md). Keep its headings and field labels exactly; `run-test-cases` parses them. List only the assumptions a case actually needed.
- **Expected results are observable:** what the user sees or what the request carries, never "works as expected".
  > The form is not submitted, the required-field message shows below the field, and the user stays on the form.
- **Traceability** lists only the sources that support the case, with the Figma node id where the tool gives one.
- **Source:** `Jira`, `Figma`, `Jira + Figma`, `Jira + Figma + Regression`, or `Rule` for request-trap cases.
- **Priority:**
  - Critical: blocks a main workflow, loses data, or opens a permission hole.
  - High: an acceptance criterion, main workflow, key validation or major error state.
  - Medium: secondary flow, normal edge case, responsive, non-blocking validation.
  - Low: minor UI or accessibility detail.
- **Ids:** `TC-001` upward, never reused. When updating a file, keep the ids of cases that still describe the same scenario, add new ids after the highest one, and never renumber.

## Before saving

Check: every acceptance criterion covered, no duplicates, every expected result observable, every case has a priority and a source, every conflict is a `GAP`, nothing invented, Coverage Summary counts match the cases.

Save to `<feature-root>/TEST_CASES.md`; `run-test-cases` looks there. If no feature root is given and none can be found from the Jira key or the branch, ask. When updating, edit the existing file in place. Write no implementation code.

## Final reply

Case count, categories covered, requirement and Figma coverage, the `Needs confirmation` items, and the file path. Keep it short. Outside the feature workflow, offer to run the cases with `run-test-cases`.
