---
name: thermonuclear-refactor
description: Strict, read-only structure review of a restructure refactor. Finds where the code could be made much simpler without changing behaviour, checked against the prod reference and the repo rules. Adapted from Cursor's thermo-nuclear code quality review. Restructure refactors only, not TS ports or DS migrations.
disable-model-invocation: true
---

# Thermonuclear refactor review

Read-only: never edit, stage or commit.

Restructure refactors only. A TS port or DS migration keeps its parity rules (the "Migrating" section of [design-system.md](../../rules/design-system.md)). If the diff is one, say so and stop.

## Rules that win

`CLAUDE.md` and every file in `.claude/rules/` win over anything here. Read them; do not restate them in the report. Most used here: [review-checklist.md](../../rules/review-checklist.md) (Structure section and "Not a finding"), [feature-structure.md](../../rules/feature-structure.md), [frontend-conventions.md](../../rules/frontend-conventions.md), [design-system.md](../../rules/design-system.md).

## Inputs

- The refactor folder. Ask if it was not given.
- The prod reference: the old folder while it still exists side by side, otherwise the merge-base with the main branch (e.g. `origin/main`). Fetch first, and diff against the merge-base, not the main branch's tip.

## Goal

Be ambitious. Look for the move that makes whole branches, helpers, modes or layers disappear, not a tidier version of the same idea. A refactor that moves complexity around without deleting it is not done. Behaviour and rendered look stay exactly as in prod.

## Steps

1. **Checks.** Run the project's full typecheck script (e.g. `npm run typecheck`, never filtered), `npx eslint <refactor folder>` and the project's test script on the tests folder (e.g. `npx vitest run <tests folder>`). Note the counts.
2. **Move map.** List what moved and what was rewritten. A move is not a finding.
3. **Parity.** Compare each rewritten file with the prod reference. A difference in behaviour or look is either in `CHANGE_LOG.md` or a High finding. Only what the refactor caused counts. Anything that behaves the same on prod goes to a separate "prod bugs" list.
4. **Structure.** Ask every question below of each rewritten area.

## Questions

- Does it still behave and look like prod?
- Is there a simpler version where branches, helpers or layers disappear?
- Did a file pass 1,000 lines, or could a big one split into components and hooks?
- Are there one-off `if`s in busy flows, or the same condition in several places?
- Is each piece in the folder `feature-structure.md` says?
- Does it reuse what already exists: DS components, the project's pagination wrapper, the `alert` singleton, existing hooks and helpers?
- Do the types say what the data really is: no casts, `any`, needless optionals or guessing fallbacks?
- Do independent requests run in parallel, and does state that changes together update together?
- Does every wrapper and abstraction earn its place?

## Fixes we prefer

- Delete a layer rather than polish it.
- Change the state shape so the conditions disappear.
- One default flow with fewer exceptions.
- Logic tangled into a busy flow gets its own function or component. Repeated conditions become a lookup map.
- A big file splits into `components/` and `hooks/` folders per `feature-structure.md`. A shared helpers file only when 2+ files import it.
- Feature-only logic leaves shared pieces. A shared component may take a consumer opt-in flag.
- Independent requests run in parallel (`useQueries`, `Promise.all`). Related state updates in one step.

Never suggest state machines, policy objects, dispatcher classes or a generic mechanism for one case.

## Before you report

- **No half-done research.** If you can open the caller, consumer, service or prod file, check it before reporting.
- **Honest severity.** A High that is not really High costs trust.
- **Intended changes.** Do not report what the refactor means to change, unless it reaches further than the author likely knows.
- **Proof.** Every finding has code proof and the simpler code. No proof, no finding.

## Severity

Use the levels in `review-checklist.md`:

- **High:** a parity break.
- **Medium:** a missed big simplification, a file past 1,000 lines, tangled branching, the wrong layer, a duplicated helper.
- **Low:** wording and small tidy-ups.

## Output

Publish the report as an Artifact. Order: parity breaks, missed big simplifications, tangled branching, types and boundaries, file size and splitting, readability.

```
[severity] path:line — issue.
Code: <what is there now → why it is more than needed>. Checked: <what you read or ran>.
Simpler: <the simpler code or its shape>. Disappears: <branches, files or lines removed>.
```

Parity findings add `App: <URL · steps · expected vs actual>`.

Prefer a few strong findings over many small ones. Lows go in a "Skim list", one line each.

The report holds: the check counts, the move map, the findings, the prod bugs list, the counts (high · medium · low), and a verdict of "done" or "more to delete".

Tone: direct and plain, never rude. If the code got messier, or a big simplification was missed, say so clearly.
