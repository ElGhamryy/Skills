# Design System

`src/design-system` is the component source of truth. This file is the only place design system rules live. Other files link here and do not restate them.

New code imports from the DS barrel, never from `@mui/material`. MUI is legacy: it still renders unmigrated pages, and it is not a pattern to copy.

## Rules

### Components

- **Search the catalog first.** Before you build a component or reuse a legacy shared one, list `src/design-system/components/*` and `src/design-system/assets/*` and grep for it. Do not assume the DS lacks something. See [Catalog](#catalog).
- **Never hand-roll what the DS ships.** A raw `<table>`, a bespoke dropdown, a hand-made modal, plus SCSS to make it match, is the most common and most expensive mistake here.
- **If the DS has no equivalent, stop and flag the gap.** Do not build a lookalike. See [Known gaps](#known-gaps).
- **Layout containers are a plain `<div className>`** with the layout in SCSS, unless the DS ships its own layout container. A DS that mirrors Figma components often ships no `Box` or `Stack`, because a generic container is not a Figma component.
  - `Stack` gave `display: flex` and `flex-direction: column` for free. A `div` gives neither, so put both in the SCSS.
  - A DS `Grid` is often a 12-column page grid, not a flex-row helper. Check what yours is before you swap MUI `Grid` for it.
- **Prefer a semantic DS component over a raw element** for anything that is not a layout container: `Typography` over `<p>` or `<span>`, `Button` over `<button>`.

### Text

- **All standalone user-facing text goes through DS `Typography`** with a DS `variant`. Never raw text carried by hardcoded font CSS, and never MUI `Typography`.
- **Text a DS parent already styles stays as it is.** Button label, Chip, Badge, MenuItem and Alert message do not get wrapped again.
- **`variant` sets the scale, `as` sets the element.** Each variant has a default tag: heading variants render `h1` or `h2`, body variants render `p`, caption variants may render `span`. Read the DS source for the real mapping.
  - Pass `as` whenever the tag you want differs from the default. A metric styled with a heading variant needs `as="p"` (or `as="div"` for stat tiles), or it becomes a document heading. It looks the same, which is what makes it dangerous.
  - When migrating, compare the tag MUI rendered with the DS default. MUI `body1` and `body2` both render `p`.
- **Colour text through `Typography color=`**, not a container `color:`. If `Typography` defaults to `color: "inherit"`, a colour on a wrapper styles every descendant and flattens the hierarchy. Set the colour (e.g. `color="text-primary"` or `color="text-secondary"`) per `Typography`.
- **No hardcoded user-facing strings.** `aria-label`, `placeholder`, `title` and `alt` go through the translation function `t()`, and the key must exist in every supported language.

### Chrome and layout

- **The DS owns all chrome.** Padding, radius, colour, border, shadow, and hover, selected and disabled states belong to the component. Never write consumer CSS to override them.
- **If the DS render differs from the design, flag it.** It is a divergence for design sign-off or a DS fix. Do not patch around it in the consumer.
- **Layout between components is yours.** Containers, gaps, margins and grid. Do not lean on a component's internal padding for spacing. MUI components like `Checkbox` carry internal padding that consumers often used as vertical rhythm. A DS one may have none, so the container must declare its own `gap`.
- **Do not re-declare what a DS component already applies.** If a DS `Button` size already sets its font, consumer font CSS on it is dead weight. Read the component's module SCSS first.
- **DS class names may be hashed at build time** (CSS modules). Consumer SCSS and test queries cannot target them, by design. Query tests by role, accessible name, or an `id` or `data-*` the consumer set.

### Tokens

Tokens are the reference, not the design file. A design that hands over `px` or hex is giving a value, not authority.

- **Use `--ds-*` tokens** over hardcoded `px` and hex.
- **Resolve the token. Do not trust its name.** Open the primitives file (e.g. `tokens/_primitives.scss`) and confirm the number. Names can be renumbered, so a `sm` radius may not be the value you expect. Ramps can have defects too:
  - two steps of one ramp with the same value.
  - a step equal to a step of another colour's ramp.
  - a lighter step sitting above a darker one.
- **Exact match: swap it quietly.** Check that the `--ds-*` var is exported (e.g. in `tokens/index.scss`) and that its value is identical.
- **No exact match: snap to the nearest already-exported token** and say the value moved, with the old and new value. Do not keep the literal because the design said so, and do not add a token to preserve a one-off.
- **Measure "nearest". Do not eyeball the hex.** Compare ΔE2000 across the candidate steps. The closest-looking hex is not always the closest colour.
- **A missing token is often a missing export.** The primitives file may hold full ramps while the export file exposes only a subset. Check both before you call it a DS gap, and prefer an exported grade over adding an export.
- **For text colour, check contrast first.** Semantic tokens are not automatically accessible. A semantic text token (e.g. an error text colour) can fail WCAG AA for normal text on white. Pick a step that passes and note why at the call site.
- **Prove a swap is value-identical by diffing compiled CSS.** Compile the file, `git stash` it, compile again, `diff`. Equal insertion and deletion counts are the signal. Do the same against the whole compiled `:root` when you touch the token export file.
- **Never tokenize dead rules.**

**Standing exceptions.** A literal is correct in these cases. Add a one-line comment naming the token you checked and why it did not fit.

- No token exists for that class of value: alpha variants (`rgba(69,110,178,.4)`), negative spacing, percentage radii (`50%`).
- The scale skips the number and the nearest step would break a layout the design pins. Example: a `6px` flex `gap` when the space scale skips 6. A radius token with the same value is never a spacing one.
- Not a token's business: icon glyph `font-size` and `1px` hairlines.

### Type scale

If the DS exposes no `--ds-font-size-*` or `--ds-line-height-*` properties, its typography mixins are the only route to a size.

```scss
@use "design-system/tokens/typography" as t; // emits no CSS

.thing {
  @include t.text-body-regular;
}
```

- **Never `@use` a token module that emits CSS in a component stylesheet.** If it emits the whole `:root` token block, every importer gets a copy.
- **The mixins may also set `font-family`, `font-weight` and `letter-spacing`.** Check what the element already inherits before you call a swap value-identical.
- **`font-family: var(--ds-font-family)` may not be neutral in an RTL language.** If the DS flips that var under `[dir="rtl"]` but the app sets only `lang` and never a `dir` attribute, Latin text inside the RTL UI changes typeface.

### Global CSS you cannot beat

- A non-`!important` declaration never beats an `!important` one, whatever the specificity.
- A global stylesheet may have rules like `button { font-family: … !important; text-transform: capitalize !important; }`. Every native `<button>` inherits it, including DS `Button`, whose own `font-family` loses.
- If capitalisation or font on a DS control looks wrong, look for such a global first. Raise it as a DS or global-CSS issue. Do not add an `!important` in your feature.
- Delete dead overrides. Do not leave CSS that reads as working intent but never applies.

### Feedback

- Use the DS feedback API (e.g. an `alert` singleton with `alert.success`, `alert.error`, `alert.show`). Not legacy snackbar hooks or MUI `Snackbar`.
- If the DS feedback API does not translate, wrap `message` and `title` in `t()` at the call site.
- When migrating, trace indirect feedback too. A redux snackbar that renders MUI one layer down is still MUI.

### Migrating a MUI module to the DS

- **Pure swap.** Change identity only. Every prop passes byte-identical to the legacy code. No added `|| undefined`, `?? ""`, `?.`, ternaries, `.toString()`, guards, "while I'm here" fixes or legacy-bug fixes. The only allowed change is the component rename plus the minimal contract bridge the DS API forces.
  - One exception: if the DS component drops a masking MUI did (MUI `TextField` turned `undefined` into `""`, and a DS `Input` may not, which causes a controlled/uncontrolled warning), a consumer `?? ""` is parity. Restoring a clean console that MUI had is allowed. Fixing a legacy bug is not.
- **Same-name component, 1:1.** Button to Button, Chip to Chip, Dialog to Dialog. Confirm the name in the DS source and do not guess. Residual `@mui` in your files must be 0.
- **Never guess, never punt.** Every API, prop, contract, token and value comes from a source you opened: DS source, token SCSS, the legacy file. If you cannot confirm it, stop and ask. A problem you cannot cleanly swap is solved or escalated. Never ship it with a `// flag` comment.
- **Touch only what the swap needs.** No refactor, rename or reformat of untouched code.
- **DS file edits (`src/design-system/**`) are a separate concern.** Flag them for their own commit and review. Never bundle them into a consumer swap.
- **A shared component is frozen.** If it is referenced outside the module, never silently drop a prop from its public API. A restyle that leaks into other consumers must be gated, not applied globally.
- **An orphaned file (0 references) stays MUI-intact.** Keep it with a `// DEPRECATED (<reason>): 0 references, rollback-safe` header and do not migrate it. Inline dead code (unused imports, dead SCSS) is removed.
- **Pick the tool that answers the question.** A finding from the wrong tool is a guess.
  - Text patterns (residual `@mui`, hardcoded `px` or hex or strings, legacy classNames): `grep`. A hit proves a string is present, not that it is used, so confirm by reading.
  - "Is this symbol dead?" and "who consumes this shared component?": find references.
  - "Is the swap correct?": read the file.
- **Never write a `.Mui*` selector in new SCSS.** The rule keeps parsing after the component migrates but matches nothing, so a regression can hide behind it. A `.Mui*` rule you inherit is dead only if nothing still renders it. If a still-MUI sibling or an orphan uses it, it is live, so keep it.
- **A partial migration is fine when chosen.** Record every remaining MUI file, and flag any migrated DS parent that renders a still-MUI child.

## Reference

### Catalog

The DS barrel (`src/design-system/index.ts`) is the full list of what you can import. Read it before you decide something is missing. Do not rely on memory.

Watch for names that mean something different from MUI. For example, a DS `Link` may be a URL **input**, not a hyperlink, and a DS `Grid` may be a 12-column page grid, not a flex-row helper.

### Which component for what

- **Icons.** Every icon glyph (e.g. Font Awesome) renders through DS `Icon` (`<Icon icon={faXmark} size={16} />`) if the DS has one, never the icon library's component directly.
  - Glyph style comes from the import package.
  - Use the `Icon`'s `size` and `color` props with the sizes and tokens it allows, not `font-size` or `color` in SCSS.
  - Pass `aria-label` when the icon carries meaning. Otherwise it is decorative.
  - Icon-only controls get a label on the DS `Button`.
- **Buttons.** DS `Button`. Not the legacy shared button, not MUI `Button`, not `<button>`.
- **Tooltips.** DS `Tooltip`. Check its `placement` options against the MUI ones you are replacing.
- **Date inputs.** The DS date picker. Read its props: required props and single-date or time options may differ from the legacy picker.
- **Paginated lists.** Use the project's pagination wrapper if it has one, never DS `Pagination` directly. Read the wrapper first: it may supply the translation function, fallbacks for the API's pagination fields and `Number()` casts that many call sites rely on. It may also have its own `onChange` signature and a default container margin the consumer must zero out.
- **Legacy shared components still in use** (tooltips, date pickers, avatars, page headers, input wrappers): use the DS equivalent in new work (`Tooltip`, the DS date picker, `Avatar`, `Input`).

### Known gaps

Things a DS commonly lacks. Confirm in yours before you flag one:

- No transition primitive (`Slide` or `Fade`).
- A button size the design uses but the DS does not ship.

### Contracts that commonly differ from MUI

These are easy to get wrong. Check yours in the DS source at every call site.

| Component | Contract |
|---|---|
| `Tabs`, `ButtonGroup` | `onChange(value)` where MUI passed `(event, value)`. A handler written for MUI's signature reads the value from the wrong parameter and silently does nothing. |
| `Input` and other fields | `error` may **render its value** (MUI's was boolean). Then pass `error={x ? t(key) : undefined}`. Use `undefined`, never `""`. |
| `Toggle`, `Checkbox` | May forward the ref to a **visually hidden `<input>`** and spread unknown props onto it. Anything that clones its child to attach a ref and pointer listeners (tooltip, popover) must wrap them in a real element, or the hit target is tiny and unreachable by mouse and touch. |
| `Typography` | May default to `<p>`. Nested inside a DS component that already renders a `<p>`, it gives `validateDOMNesting`. Fix at the call site with `as="span"`, never in the shared component. |
| `Tabs` | A tab item may carry no `id`. Use a height option the DS provides when the fixed row height does not suit the header, not consumer CSS. |
| `Accordion` | If its state CSS is pinned to an exact depth, the trigger must stay the **immediate** child of its item. |
| `t(key, …, { el })` | An interpolated element is spliced into an array, so it needs a `key` or React warns. Add the `key`. Never edit the shared translation hook. |

### Elsewhere

- RTL strategy: the DS's own docs, if it has one. Directional layout uses logical properties; see the Styling section of [frontend-conventions.md](frontend-conventions.md).
- Per-component props and token values: the DS's per-component docs (e.g. `src/design-system/components/**/*.md`). They are the system of record, so do not mirror them elsewhere.
