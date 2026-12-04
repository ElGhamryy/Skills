# Design System

`src/design-system` is the component source of truth. This file is the only place design system rules live. Other files link here and do not restate them.

New code imports from the DS barrel, never from `@mui/material`. MUI is legacy: it still renders unmigrated pages, and it is not a pattern to copy.

## Rules

### Components

- **Search the catalog first.** Before you build a component or reuse a legacy shared one, list `src/design-system/components/*` and `src/design-system/assets/*` and grep for it. Do not assume the DS lacks something. See [Catalog](#catalog).
- **Never hand-roll what the DS ships.** A raw `<table>`, a bespoke dropdown, a hand-made modal, plus SCSS to make it match, is the most common and most expensive mistake here.
- **If the DS has no equivalent, stop and flag the gap.** Do not build a lookalike. See [Known gaps](#known-gaps).
- **Layout containers are a plain `<div className>`** with the layout in SCSS. The DS ships no `Box` or `Stack` by design: it mirrors Figma components, and a generic container is not one.
  - `Stack` gave `display: flex` and `flex-direction: column` for free. A `div` gives neither, so put both in the SCSS.
  - DS `Grid` is a 12-column page grid on the MUI Grid v2 API. It is not a flex-row helper, and it replaces MUI Grid v1 only.
- **Prefer a semantic DS component over a raw element** for anything that is not a layout container: `Typography` over `<p>` or `<span>`, `Button` over `<button>`.

### Text

- **All standalone user-facing text goes through DS `Typography`** with a DS `variant`. Never raw text carried by hardcoded font CSS, and never MUI `Typography`.
- **Text a DS parent already styles stays as it is.** Button label, Chip, Badge, MenuItem and Alert message do not get wrapped again.
- **`variant` sets the scale, `as` sets the element.** Each variant has a default tag: `page-header` is `h1`, `h2-*` is `h2`, `subtitle-*` and `body-*` are `p`, `caption-*` are `span`.
  - Pass `as` whenever the tag you want differs from the default. A metric styled `h2-semibold` needs `as="p"` (or `as="div"` for stat tiles), or it becomes a document heading. It looks the same, which is what makes it dangerous.
  - When migrating, compare the tag MUI rendered with the DS default. MUI `body1` and `body2` both render `p`.
- **Colour text through `Typography color=`**, not a container `color:`. `Typography` defaults to `color: "inherit"`, so a colour on a wrapper styles every descendant and flattens the hierarchy. Use `color="text-primary"` or `color="text-secondary"` per `Typography`.
- **No hardcoded user-facing strings.** `aria-label`, `placeholder`, `title` and `alt` go through `lucLocal` or `t`, and the key must exist in both En and Ar.

### Chrome and layout

- **The DS owns all chrome.** Padding, radius, colour, border, shadow, and hover, selected and disabled states belong to the component. Never write consumer CSS to override them.
- **If the DS render differs from the design, flag it.** It is a divergence for design sign-off or a DS fix. Do not patch around it in the consumer.
- **Layout between components is yours.** Containers, gaps, margins and grid. Do not lean on a component's internal padding for spacing. MUI `Checkbox` had 9px of internal padding that consumers used as vertical rhythm. The DS one is `padding: 0`, so the container must declare its own `gap`.
- **Do not re-declare what a DS component already applies.** DS `Button` `size="md"` already includes `text-body-medium`, so consumer font CSS on it is dead weight. Read the component's module SCSS first.
- **DS class names are hashed at build time.** Consumer SCSS and test queries cannot target them, by design. Query tests by role, accessible name, or an `id` or `data-*` the consumer set.

### Tokens

Tokens are the reference, not the design file. A design that hands over `px` or hex is giving a value, not authority.

- **Use `--ds-*` tokens** over hardcoded `px` and hex.
- **Resolve the token. Do not trust its name.** Open `tokens/_primitives.scss` and confirm the number. Names have been renumbered: `$radius-sm` moved from 4px to 6px. The ramps have defects too:
  - `warning-700` and `warning-800` are both `#a64c01`.
  - `warning-900` equals `error-900` (`#621b16`).
  - `warning-400` is lighter than `warning-300`.
- **Exact match: swap it quietly.** Check that the `--ds-*` var is exported in `tokens/index.scss` and that its value is identical.
- **No exact match: snap to the nearest already-exported token** and say the value moved, with the old and new value. Do not keep the literal because the design said so, and do not add a token to preserve a one-off.
- **Measure "nearest". Do not eyeball the hex.** Compare ΔE2000 across the candidate steps. `#c3332a` is 5.05 from `error-800` and 7.12 from `error-600`, so the closest-looking hex is not always the closest colour.
- **A missing token is often a missing export.** `_primitives.scss` has full 11-step ramps, and `tokens/index.scss` exports a subset: `error` 6 of 11, `success` 3, `warning` 5. Check both before you call it a DS gap, and prefer an exported grade over adding an export.
- **For text colour, check contrast first.** Semantic tokens are not automatically accessible. `--ds-text-error` is `error-500`, which is 3.68:1 on white and fails WCAG AA for normal text. Pick a step that passes and note why at the call site.
- **Prove a swap is value-identical by diffing compiled CSS.** Compile the file, `git stash` it, compile again, `diff`. Equal insertion and deletion counts are the signal. Do the same against the whole compiled `:root` when you touch `tokens/index.scss`.
- **Never tokenize dead rules.**

**Standing exceptions.** A literal is correct in these cases. Add a one-line comment naming the token you checked and why it did not fit.

- No token exists for that class of value: alpha variants (`rgba(69,110,178,.4)`), negative spacing, percentage radii (`50%`).
- The scale skips the number and the nearest step would break a layout the design pins. Example: a `6px` flex `gap`, because the space scale runs 4, 8, 10 and `--ds-radius-sm` is 6px but is a radius token and never a spacing one.
- Not a token's business: Font Awesome glyph `font-size` and `1px` hairlines.

### Type scale

There are no `--ds-font-size-*` or `--ds-line-height-*` properties. The mixins are the only route to a size.

```scss
@use "design-system/tokens/typography" as t; // emits no CSS

.thing {
  @include t.text-body-regular;
} // 14/18/400
```

- **Never `@use "design-system/tokens"` in a component stylesheet.** It emits the whole `:root` token block (about 438 lines) into every importer.
- **The mixins also set `font-family`, `font-weight` and `letter-spacing`.** Check what the element already inherits before you call a swap value-identical.
- **`font-family: var(--ds-font-family)` is not neutral in Arabic.** The DS flips that var under `[dir="rtl"]`, but `translation/i18n.js` only sets `html[lang="ar"]` and never a `dir` attribute. Arabic glyphs still fall back correctly. Latin text inside the Arabic UI changes typeface.

### Global CSS you cannot beat

- A non-`!important` declaration never beats an `!important` one, whatever the specificity.
- `src/App.scss` has `button { font-family: … !important; text-transform: capitalize !important; }`. Every native `<button>` inherits it, including DS `Button`, whose own `font-family` loses. Only `Accordion`'s trigger fights back (`text-transform: none !important`, with a comment saying why).
- If capitalisation on a DS control looks wrong, that global is the cause. Raise it as a DS or global-CSS issue. Do not add an `!important` in your feature.
- Delete dead overrides. Do not leave CSS that reads as working intent but never applies.

### Feedback

- Use the DS `alert` singleton: `alert.success`, `alert.error`, `alert.show`. Not `useHandleSnackBar`, `handleShowSnackBarHook` or MUI `SnackBar`.
- `alert` does not translate. Wrap `message` and `title` in `lucLocal` at the call site.
- When migrating, trace indirect feedback too. A redux snackbar that renders MUI one layer down is still MUI.

### Migrating a MUI module to the DS

- **Pure swap.** Change identity only. Every prop passes byte-identical to the legacy code. No added `|| undefined`, `?? ""`, `?.`, ternaries, `.toString()`, guards, "while I'm here" fixes or legacy-bug fixes. The only allowed change is the component rename plus the minimal contract bridge the DS API forces.
  - One exception: if the DS component drops a masking MUI did (MUI `TextField` turned `undefined` into `""`, and DS `Input` does not, which causes a controlled/uncontrolled warning), a consumer `?? ""` is parity. Restoring a clean console that MUI had is allowed. Fixing a legacy bug is not.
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
- **Never write a `.Mui*` selector in new SCSS.** The rule keeps parsing after the component migrates but matches nothing, which is how a font-size regression once hid. A `.Mui*` rule you inherit is dead only if nothing still renders it. If a still-MUI sibling or an orphan uses it, it is live, so keep it.
- **A partial migration is fine when chosen.** Record every remaining MUI file, and flag any migrated DS parent that renders a still-MUI child.

## Reference

### Catalog

Everything the barrel exports. Re-check `src/design-system/index.ts` before relying on this list.

| Group           | Exports                                                                                                                                                                                                                                                                     |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| actions         | `Button` `ButtonGroup` `Tabs` `Pagination` `Pager`                                                                                                                                                                                                                          |
| fields          | `Input` `Dropdown` `Search` `Keywords` `PhoneNumber` `FileUpload` `Link`                                                                                                                                                                                                    |
| selectors       | `Checkbox` `Radio` `Toggle` `Menu` `Accordion` `SelectCard` `Rating`                                                                                                                                                                                                        |
| alerts / badges | `Alert` · the `alert` singleton · `Badge` `Chip`                                                                                                                                                                                                                            |
| layout          | `Grid` `Divider`                                                                                                                                                                                                                                                            |
| navigation      | `MainNav` `MainNavRail` `SecondaryNav` `NavigationItem` `TopHeader`                                                                                                                                                                                                         |
| assets          | `Typography` `Table` `Dialog` `Drawer` `Card` `Popover` `Tooltip` `DateRangePicker` `Avatar` `AvatarStatus` `Spinner` `Skeleton` `Slider` `Stepper` `ProgressBar` `ProgressRing` `EmptyState` `Notification` `Icon` `Beacon` `WizardActionBar` + logo and product-icon sets |

Two traps: `Link` is a URL **input**, not a hyperlink. `Grid` is a 12-column page grid, not a flex-row helper.

### Which component for what

- **Icons.** Every Font Awesome glyph renders through DS `Icon` (`<Icon icon={faXmark} size={16} />`), never `<FontAwesomeIcon>` directly.
  - Glyph style comes from the import package.
  - Use `size` (10, 12, 14, 16, 18, 24, 36, 48) and `color` tokens, not `font-size` or `color` in SCSS.
  - Pass `aria-label` when the icon carries meaning. Otherwise it is decorative.
  - Icon-only controls get a label on the DS `Button`.
- **Buttons.** DS `Button`. Not `src/shared/lucButton/lucButton.js`, not MUI `Button`, not `<button>`.
- **Tooltips.** DS `Tooltip`. Its `placement` set matches MUI's 12 options.
- **Date inputs.** DS `DateRangePicker` (`customSingleDay` for one date, `hasTimePicker` for time). `sidebarOptions` is **required**, unlike the legacy `src/shared/customDateRangePicker/`.
- **Paginated lists.** `CustomPagination`, never DS `Pagination` directly. It lives at `src/components/CustomPagination/CustomPagination.js`. Use `src/components/pagination` if that folder exists. It supplies `t={lucLocal}`, the `pagination` envelope fallbacks and the `Number()` casts that 55+ call sites rely on. Its `onChange` is `(event, page)` with `event` always `null`, and its container ships `margin: 10px 4px 40px` for the consumer to zero out.
- **Legacy shared components still in use:** `CustomInfoToolTip`, `customDateRangePicker`, `UserAvatar`, `LucPageHeader`, `InputWithShrinkLabel`. Use the DS equivalent in new work (`Tooltip`, `DateRangePicker`, `Avatar`, `Input`).

### Known gaps

- No transition primitive (`Slide` or `Fade`).
- No 32px button size.

### Contracts that differ from MUI

Each of these shipped as a real defect during the Location Manager migration. Check them at every call site.

| Component                   | Contract                                                                                                                                                                                                                                                                                   |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Tabs`, `ButtonGroup`       | `onChange(value)`. MUI passed `(event, value)`. A handler written for MUI's signature reads the value from the wrong parameter and silently does nothing.                                                                                                                                  |
| `Input` and other fields    | `error` **renders its value** (MUI's was boolean). Pass `error={x ? lucLocal(key) : undefined}`. Use `undefined`, never `""`.                                                                                                                                                              |
| `Toggle`, `Checkbox`        | `forwardRef<HTMLInputElement>`, with unknown props spread onto a **visually hidden 1×1 `<input>`**. Anything that clones its child to attach a ref and pointer listeners (tooltip, popover) must wrap them in a real element, or the hit target is 1px and unreachable by mouse and touch. |
| `Typography`                | Defaults to `<p>`. Nested inside a DS component that already renders a `<p>`, it gives `validateDOMNesting`. Fix at the call site with `as="span"`, never in the shared component.                                                                                                         |
| `Tabs`                      | `TabItem` carries no `id`. `autoHeight` is the sanctioned escape hatch when the fixed 48px row does not suit the header it sits in.                                                                                                                                                        |
| `Accordion`                 | Nesting is supported and isolated, but `Accordion.Trigger` must stay the **immediate** child of `Accordion.Item`. The state CSS is pinned to that exact depth.                                                                                                                             |
| `lucLocal(key, "", { el })` | An interpolated element is spliced into an array, so it needs a `key` or React warns. Add the `key`. Never edit `useSafeTranslation`.                                                                                                                                                      |

### Elsewhere

- RTL strategy: `src/design-system/agent/CLAUDE.md`, section "RTL strategy". Directional layout uses logical properties; see the Styling section of [frontend-conventions.md](frontend-conventions.md).
- Per-component props and token values: `src/design-system/components/**/*.md`. They are the system of record, so do not mirror them elsewhere.
