# Review Checklist

What every review checks, and how serious each miss is. This file is the only place the checklist lives. Skills link here and do not restate it.

Use it when you review a diff, and as a self-check before handing work to review.

## Severity

- **High:** wrong behaviour a user can hit against production, a crash, data loss, a broken build or CI, or a broken safety net.
- **Medium:** a rule break, a test gap, or waste.
- **Low:** no effect on behaviour.

## Checklist

### Behaviour and parity

1. **High.** Anything that differs from production is in the plan or `CHANGE_LOG.md`.
2. **High.** What did the diff remove or change (a loader, guard, wrapper, unmount, prop)? Check what relied on it.
3. **High.** Shared piece changed: every consumer still renders and behaves the same. Flag it in the PR. Shared means more than one consumer, found by references, wherever the file lives.
4. **High.** Feature-only logic stays out of shared components and helpers: it lives in the feature, or behind the consumer's opt-in.
5. **High.** Props and arguments match what the receiver reads (JS gives no error on a wrong name).
6. **High.** Optional or missing API fields are handled; nothing crashes on `null`.

### Requests and data

7. **High.** Every input is in the query key: late answers never replace newer data, no stale rows.
8. **High.** A mutation refreshes everything it changed.
9. **High.** A second click or submit while pending does nothing harmful.
10. **High.** One action sends one request.
11. **Medium.** API data rendered as returned: no casts or invented fallbacks. `??` or `||` is fine for a field known to be sometimes missing (`list ?? []`), never to guess between fields or hide a shape nobody checked. Fix the type instead.
12. **Medium.** Requests that don't depend on each other run in parallel: no needless `enabled` chain or one `await` after another.

### States

13. **High.** Loading, empty, error, disabled and no-permission states each show the right thing, with no flash between them.
14. **High.** A failure shows as a failure, once, and the user can recover (retry, re-enabled button).
15. **High.** A form or check never uses data that has not loaded yet.
16. **High.** Lists: search, sort, filter reset to page 1; deleting the last row steps back.
17. **High.** State that changes together updates together; the screen never shows a half-applied change.

### Locale, layout, access

18. **High.** Every new string in every supported language; nothing untranslated reaches the screen.
19. **High.** RTL languages and layout correct at the project's supported screen widths.
20. **Medium.** Interactive elements: label, keyboard, focus.
21. **Medium.** DS component used where one exists; DS contracts kept; no override of DS chrome.

### Structure

22. **Medium.** No file pushed from under 1,000 lines to over 1,000.
23. **Medium.** No one-off `if` added to an unrelated or already busy flow; give it its own function or component.
24. **Medium.** A condition repeated in several places becomes one lookup map.
25. **Medium.** No copy-pasted logic, and no new helper that copies one the codebase already has.
26. **Medium.** Files and logic sit where [feature-structure.md](feature-structure.md) says (e.g. API reshaping in the service, not the component).
27. **Medium.** A refactor makes the code simpler, not just moved: fewer pieces to understand.
28. **Medium.** No casts, `any`, `unknown` or needless optional types in source code; a loose object shape gets a named type.
29. **Low.** No pass-through wrapper or helper that adds nothing.
30. **Low.** No "temporary" hack without a ticket to remove it.

### Build and code

31. **High.** Full typecheck (not filtered) passes; the app compiles with no overlay.
32. **Medium.** Effects that start a timer, listener or subscription clean up; no `&&` rendering `0`.
33. **Low.** No leftovers: unused props, imports, branches, styles, docs or stories describing old behaviour.
34. **Low.** Repo style rules (`?.`, comments, naming); the formatter did not touch unrelated lines.

### Tests

35. **High.** No test weakened, skipped or changed after red without approval.
36. **Medium.** Revert check: remove each guard or branch the diff added; a test goes red.
37. **Medium.** No assertion that cannot fail; mocks do not hide the code under test; no `as any`.
38. **Low.** Titles say what the user sees; no fixed waits that can flake.

## Not a finding

- Same on production: it goes to the prod-bug list, not the fix list.
- Anything in the feature's Deferred list.
- DS look vs the old design: that is for design sign-off.
- Structure problems in code the diff did not add or change.

## Before you say done

- Record failing tests on a clean HEAD first, so old failures are not counted as new.
- Name what was not browser-checked, and why.
