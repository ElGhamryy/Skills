# Business Requirements Template

Copy this structure into `BusinessRequirements.md`. It's a lightweight ADR/PRD hybrid — Nygard's five-field ADR skeleton, reframed from "architecture" to "product." Keep it a one-pager; this isn't the place for options analysis (save tradeoff comparisons for `Architecture.md` if they're purely technical).

Mark every line drafted from code inference (not confirmed by a human) with `[INFERRED — verify]` directly below it. Never mark a line inferred just because it's obviously true from reading the UI (e.g. "this is a search page") — reserve it for claims about *why* a feature exists or *what* business rule drives a piece of logic.

```markdown
# <Feature Name> — Business Requirements

**Status:** Draft <!-- Draft | Approved | In Progress | Done -->

## Context & Problem

What problem does this feature solve? What was happening before it existed?

[INFERRED — verify]

## Decision & Requirement

What are we building, and what's explicitly in/out of scope?

[INFERRED — verify]

## Consequences & Impact

User-facing impact, business impact, known risks or tradeoffs.

[INFERRED — verify]

## References

- PROJ-1234 — short description of what the ticket covers
```

## Why link, don't copy, for JIRA references

The ticket is the system of record for ephemeral state (status, assignee, sprint) — copying that into a doc means it drifts stale the moment the ticket moves. Keep the reference to an ID plus a short, stable description of *what the ticket covers*, not its current state. If the team has Confluence/Atlassian Smart Links available, prefer those over plain text for a live-updating card.
