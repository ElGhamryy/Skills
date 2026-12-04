---
name: document-feature
description: Generate or refresh feature-level documentation for this React frontend - a black-box conceptual overview, a detailed architecture doc, and a business-requirements doc, with branded SVG diagrams drawn by the diagram-design skill and published as Storybook MDX pages. Use whenever the user asks to "document this feature/page/component", "write up how X works", "explain the architecture of X", wants data-flow or architecture diagrams for part of the codebase, or just finished building a feature that has no docs/ folder yet. Docs live in a docs/ subdirectory colocated with the feature (e.g. src/pages/socialListing/QuickSearch/docs/).
---

# Document Feature

Stack and code conventions live in `CLAUDE.md` — this skill only covers the documentation workflow.

## Why this shape

Reading a new feature cold is expensive. A reader who opens a deep technical doc first has to reconstruct the big picture from a pile of detail. Order matters: give the black box first — what goes in, what comes out, the handful of moving parts — so the reader has a map, *then* let them zoom into the territory. This mirrors how Diataxis separates orientation from reference material, and how the C4 model zooms from context down to component rather than jumping straight to component-level detail.

## Output

Inside `<feature-root>/docs/` (create it if missing):

| File | Purpose |
|---|---|
| `Overview.md` | Black-box conceptual model. Read this first. |
| `Architecture.md` | Technical deep dive: modules, state, diagrams. |
| `BusinessRequirements.md` | Why the feature exists, scope, JIRA references. |
| `Overview.mdx` · `Architecture.mdx` · `BusinessRequirements.mdx` | Storybook pages, **generated** from the `.md` above. |
| `diagrams/` | Exported `.svg`, two per figure: light for the `.md`, `-dark` for the `.mdx`. |

**The `.md` is the source of truth.** It is what a reader sees browsing the repo or a pull request. The `.mdx` is derived from it and must never be hand-edited — see *Generating the .mdx* below.

Reference implementation: `src/pages/settings/pages/locationManagerPage/docs/`.

> Superseded: older `docs/` folders in this repo bundle all three documents into one Storybook page via a `.stories.js` whose `parameters.docs.description.component` concatenates `?raw` markdown imports. That produced one enormous untitled page with no table of contents. Don't add more. Migrating existing ones is optional and out of scope unless asked.

## Workflow

1. **Locate the feature root.** If ambiguous, ask. A feature root is the folder described in [`.claude/rules/feature-structure.md`](../../rules/feature-structure.md), not a single component nested inside one.
2. **Read before writing.** Walk the entry point (`Index.jsx`/route), hooks (`hooks/`), state (Redux slice / React Query hooks), API calls, and key child components. Don't guess at behavior from names alone — trace it through the code.
3. **Draft the three `.md` files** — see below. Write them complete, with plain `![alt](./diagrams/<slug>.svg)` placeholders where figures go.
4. **Draw the figures** with the `diagram-design` skill — see *Diagrams*.
5. **Generate the `.mdx`** from each `.md` — see *Generating the .mdx*.
6. **Validate**: `npx vitest run --mode staging .claude/skills/diagram-design/validate`
7. **Flag for review.** Say which sections are inferred and need human sign-off, especially in `BusinessRequirements.md`.

## Diagrams

**Use the `diagram-design` skill. Not Mermaid.** It is installed at `.claude/skills/diagram-design/` and already skinned to the project DS — brand-blue accent, Figtree, slate neutrals, DS error red, gold for hooks and functions. A Mermaid block in a new doc is a regression: it renders with Mermaid's own palette and auto-layout, matching neither the product nor the other figures.

Read that skill's `MAINTAINING.md` **before** drawing. It carries the rules that cost real defects to learn.

Pick the visual type from the skill's own guide (39 of them). The common ones here:

| Showing | Visual type |
|---|---|
| Components + connections in a system | Architecture |
| Decision logic with branches | Flowchart |
| Time-ordered messages between actors | Sequence |
| States + transitions + guards | State machine |
| Entities + fields + relationships | ER / data model |
| What depends on what, with fan-in | Dependency graph |

Non-negotiables, all enforced by `validate/`:

- **Two variants per figure.** `<slug>.svg` (light) goes in the `.md`; `<slug>-dark.svg` goes in the `.mdx`, because Storybook docs render on the navy `DocsPageSkin` surface and a light SVG is a white slab on it. Derive the dark one with `pipeline/darken.py` — never hand-write it.
- **Delete the intermediate `.html`.** The skill generates one and exports the SVG from it; `pipeline/export_svg.py --clean` removes it after verifying the export. Shipping both leaves two unlinked copies of one drawing, and the one nothing renders goes stale.
- **Colours come from the skin**, never from taste. `references/style-guide.md` is the source of truth and records why each value is what it is.
- **Budgets**: 9 nodes, 12 arrows, 2 accent elements per figure; sequence diagrams also cap at 5 lifelines and 1 combined fragment. Over budget means split into overview + detail, not shrink the type.
- **Alt text is the caption.** The `.md`'s alt text becomes the MDX figure caption verbatim — one string doing both jobs, so write it to read as a caption.

Cost check before you draw: each figure is hand-authored SVG, so it is minutes of work, not seconds. Diagram what a reader genuinely cannot get from a paragraph or a table. Three good figures beat eight mediocre ones, and the skill's own §2 says as much.

## Generating the .mdx

Prose, headings, lists and fenced code carry over **unchanged**. Four rewrites, and one precondition. The full specification with worked examples is in `.claude/skills/diagram-design/README.md` § *Rule — the `.mdx` is derived from the `.md`, always*. In summary:

1. **Header** — imports (`Meta`, `Markdown`, `DocsPageSkin`, `DocsFigure`, one `?raw` import per figure pointing at the **dark** variant), then `<Meta title />`, then `<DocsPageSkin />`. Start from `assets/Doc.mdx.template`. `DocsPageSkin` and `DocsFigure` are **shared** — import them from `design-system/docs`, never copy them into the feature's folder. Do **not** put `parameters={{ docs: { toc } }}` on `<Meta>`: the block only reads `of`, so on a docs-only page it is silently ignored and the rail comes from `.storybook/preview.js` instead.
2. **Tables** → `<Markdown>{`…`}</Markdown>`. Storybook 7+ dropped `remark-gfm`, so a native markdown table renders as raw pipe text. Escape every backtick and `${` inside — one stray backtick ends the template literal and the page fails with a bare "Unable to index".
3. **Images** → `<DocsFigure svg={slugSvg} caption={"alt text"} />`, importing `<slug>-dark.svg?raw`. It ships its own expand toggle, so authors do nothing per figure.
4. **Sibling `.md` links** → `?path=/docs/<storybook-id>`.
5. **Precondition**: no bare `<` or `{` outside code spans — native MDX parses prose as JSX. Check with the snippet in that README; do not use a line-based tool, which cannot strip multi-line fences and reports false positives.

Nothing enforces the derivation — no test, no build step. It holds only because you follow it.

## Overview.md (black box)

- 1-2 paragraph plain-language summary: what the feature does, who uses it, what triggers it.
- One figure — the black box. Boxes are major actors (UI layer, a hook, an API, an external entity, Redux); arrows show data-flow direction. No file line numbers, no prop names, no implementation detail — anything that changes on every refactor doesn't belong here.
- End with links to the other two docs.

## Architecture.md (deep dive)

- Directory tree with one line per file/folder on what it's responsible for.
- Key modules/hooks/components and their responsibilities.
- Figures as needed, each earning its place.
- API integration list (queries/mutations and where they live).
- **Design system usage** — for any feature on `src/design-system`, a short section covering three things a reader cannot recover from the code:
  1. **Which DS components the feature composes**, and where a legacy shared component is still rendered instead — with the reason, since "why is this one not DS yet" is the first question a maintainer asks.
  2. **Contract bridges** — any adapter the DS API forced, e.g. a handler rewritten for `onChange(value)` where MUI passed `(event, value)`. These look like arbitrary indirection until you know what they're bridging.
  3. **Open DS gaps and accepted divergences** — a component the DS doesn't ship (so the feature retains MUI or composes around it), and any place the DS render deliberately differs from the old design pending sign-off. Note them as open items with a link to the tracking ticket; do **not** restate their current status, for the same reason JIRA state isn't copied below.

  Keep it to the decisions and their reasons. Prop tables and token values belong in the DS's own component docs (`src/design-system/components/**/*.md`), which stay the system of record — don't mirror them here, they drift.

## BusinessRequirements.md

Use `references/business-requirements-template.md`. Fields: Title, Status, Context & Problem, Decision & Requirement, Consequences & Impact, References.

**JIRA references** — link only, never copy ticket state into the doc. Status, assignee, and sprint drift immediately; the ticket stays the system of record for that. Format:

```markdown
## References
- PROJ-1234 — short description of what the ticket covers
```

## Diagram anti-patterns

- **Don't let a diagram restate the code.** If it lists every prop or every line, it adds nothing over reading the file — diagram *relationships and flow*, not syntax.
- **Don't over-detail the black-box figure.** If it needs a legend to be understood, it isn't a black box any more — push that detail into `Architecture.md`.
- **Don't diagram things that change often.** Line numbers, exact prop lists and internal variable names go stale on the next refactor; stable structural relationships don't.
- **Don't split one diagram into three because it won't fit.** That is the budget telling you the figure has two subjects. Split by subject, not by overflow.

## Updating existing docs

If `docs/` already exists, read the current files first and update in place rather than regenerating. Preserve human-written edits in `BusinessRequirements.md` — only revisit `[INFERRED]` sections whose underlying code actually changed.

After editing any `.md`, regenerate its `.mdx`. After touching any figure, regenerate both variants and re-run `validate/`.
