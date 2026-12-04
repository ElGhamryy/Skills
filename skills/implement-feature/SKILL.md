---
name: implement-feature
description: Plan and implement features in this React + Vite frontend - any new feature, page, component, hook, slice or API integration, and changes to existing ones. New files are TypeScript; edits to existing `.js`/`.jsx` files stay JavaScript. Enforces step-by-step planning with pseudocode, asks clarifying questions before coding, and follows the project's file/folder conventions.
---

# Implement Feature

Conventions live in `CLAUDE.md` and `.claude/rules/`; this skill adds the workflow and the TypeScript rules. Tooling (compiler config, ESLint, aliases, CI) is in [`TYPESCRIPT.md`](../../../TYPESCRIPT.md).

**Model feature:** `src/pages/settings/pages/locationManagerPage/`. Read it for query keys, services, hooks, types, tests and fixtures.

## Language

- **New files:** TypeScript. Everything here applies.
- **Edits to an existing `.js`/`.jsx` file:** stay JavaScript, unless the task is to convert it to TypeScript (for example a TS refactor). See [Writing JavaScript](#writing-javascript).

## Workflow

1. **Clarify** — search the code first, then ask what it cannot tell you, in one batch: endpoint shape and paging, route / permission / feature flag, server state (React Query) vs shared UI state (Redux), list search / sort / filter / bulk delete (they change the paging rules), and new En/Ar copy.
2. **Locate** — map the work to the feature folder in [`feature-structure.md`](../../rules/feature-structure.md).
3. **Plan** — a numbered pseudocode plan: files, data flow, state, routes, edge cases, loading/empty/error states. Name every legacy JS module the new code imports.
4. **Confirm** — wait for approval. In plan mode, also wait after each step.
5. **Implement.**
6. **Verify** — see [Verify](#verify).
7. **Tests** — ask whether to write them with `test-feature`. Never unasked.
8. **Finish** — see [Finish](#finish).

## Data flow

No `src/services/controllers/`. A component calls a TanStack Query hook, and the hook passes the service function straight in as `queryFn` / `mutationFn`. References: `locationManagerPage/managedLocationsList/queries/useGetManagedLocations.ts` and `mutations/useSyncManagedLocations.ts`.

- **Query keys:** one `queryKeys.ts` at the feature root exporting a nested key factory, so a family is invalidated by its prefix. Every builder takes its endpoint's params type, never `params?: unknown`. Reference: `locationManagerPage/queryKeys.ts`.
- **Type the response on the endpoint** (`api.get<LocationsResponse>(url)`), not on the hook.
- **No `mappers/` for passthroughs.** `select: (res) => res?.data` stays inline.

## TypeScript scope

- New, self-contained files only: `.tsx` for JSX, `.ts` otherwise. Page entry is `Index.tsx` with a capital `I`. No barrel `index.ts` files, not even types-only ones (see frontend-conventions.md).
- Existing `.js`/`.jsx` is never renamed, migrated or retro-typed. If the change belongs in one, write JavaScript. If the task only works by converting a file, stop and ask.
- Redux (`src/utils/redux/`), routes (`src/router/`), existing `.js` services and `newServices.js` stay JS. `api.get<Response>(url)` types fine from a `.ts` caller.
- A new endpoint group is TypeScript. Where its types go: [`feature-structure.md`](../../rules/feature-structure.md#where-types-live).
- Never change `tsconfig.json`, `.eslintrc.cjs` or `vite.config.js` for a feature.

### The design system is typed

- Never `@ts-expect-error` a DS call site. A DS type error is real: a wrong prop, a wrong handler signature (`onChange(value)`, not MUI's `(event, value)`), or a value outside a `variant`/`size` union. Read the component's `types.ts`.
- Import prop types by name: `import type { TableColumn } from "src/design-system";`. Don't widen a DS union to `string`.

### Legacy JS is consumed as-is

Never declare, wrap, shim or re-export a legacy `.js` module with types, never edit it (not even a wrong JSDoc), and never bend new code around its inferred signature (dummy `children={null}` and the like). Import it plainly.

`allowJs` infers every destructured param without a default as **required**, so rendering a legacy component from `.tsx` errors. Suppress at the usage site, with a reason, one per reported position:

| Error kind | Where the directive goes |
|---|---|
| Whole element (`TS2739`, `TS2740`, `TS2741`) | `{/* @ts-expect-error … */}` on the line before the **opening tag** |
| Single attribute | `// @ts-expect-error …` on the line before that **attribute** |
| Hook or function call | `// @ts-expect-error …` before the offending argument or property line |

Run `tsc` to find the position; a misplaced directive also fails with `TS2578`. Don't chase these by adding props.

- **`.d.ts` for a legacy module** only when it states a signature `tsc` cannot infer and a reader learns what the module accepts (generic hook overloads, a callable translation signature). Props typed `unknown` with a `[key: string]: unknown` index signature are banned.
- **Four or more** `@ts-expect-error` sites for one legacy component means migrate it to the DS, not declare it.

## Typing rules

The repo config is loose: `strict` is `false` and `no-explicit-any` is `off`. Verify re-arms the lint rules from the command line, but not `strict`.

- No `any`, no `!` (use `| undefined` and `?.`), no `@ts-ignore`.
- `unknown` is a last resort too: it hides the shape just like `any`. Write the real type. Use `unknown` only when the shape truly can't be known (a `catch` error, raw `JSON.parse` output), and narrow it right away.
- Explicit props, params and non-trivial return types. No `React.FC`.
- `import type` / `export type` for type-only imports (`isolatedModules`).
- `type` over `interface`, no `I` prefix, string-literal unions over `enum`.
- Redux: type the `useSelector` state parameter with the slice shape.
- **Generic type parameters** are `T` + a name (`TItem`, `TResponse`), never a bare `T`. Type aliases keep plain names.
- **A single-parameter generic goes on a function type, not the arrow.** `vite.config.js` runs esbuild's `tsx` loader on `.ts` too, so `= <TData>(` parses as JSX and the dev server fails; `tsc` never reports it. Prettier strips `<TData,>` and lint rejects `<TData extends unknown>`. Use a type alias: `type Fn = <TData>(items: TData[]) => TData[]; export const fn: Fn = (items) => …`. Two type parameters parse fine. Check with `npx esbuild <file> --loader:.ts=tsx`.
- **`satisfies`** only when something reads the narrower type (`keyof typeof X` over an index signature). Otherwise annotate.
- **Yup:** bind each schema to its form-values type with `Yup.ObjectSchema<FormValues>`. Where `when()` or an untyped `.test()` blocks that, use a key-coverage guard, `(mode): Record<keyof FormValues, Yup.AnySchema> => ({ … })`, with an entry for every field. `as unknown as Yup.ObjectSchema<…>` is banned.
- **Storybook:** `Meta<typeof Component>` and `StoryObj<typeof meta>`.
- **A TS refactor is not a DS migration.** Say which one at Plan. A converted `.tsx` that keeps `@mui/*` or `sx` is declared debt in the plan. New `.tsx` has zero MUI.

## Imports

Relative inside the feature folder, `src/...` outside it. Never `src/pages/<ThisFeature>/…` and never a short alias (`utils/`, `pages/`) in a new file.

## Translation keys

Never inline a key string. Every key fed to `lucLocal` / `t` / `useSafeTranslation` (including DS `alert` and a field's `error`) is a `SCREAMING_CASE` constant:

```tsx
const TOOLTIP_TITLE_KEY = "socialListening.quick_search_new.tooltip_title";
<Typography>{lucLocal(TOOLTIP_TITLE_KEY)}</Typography>
```

- One file uses it: declare it above the component. Two or more, or a group: the feature's `helpers/constants.ts` (`.js` in JavaScript). An existing feature keeps the constants file it has.
- Name it for the string (`SAVE_AND_APPLY_KEY`, not `BUTTON_2_KEY`). `_KEY` for one, `_KEYS` for a map.
- Type a key map `Record<string, string>`, keyed off the same constants. Reference: `LOCATION_MANAGER_ERROR_MESSAGES` in `locationManagerPage/helpers/constants.ts`.

## Writing JavaScript

When the change belongs in an existing `.js`/`.jsx` file:

- `.js`/`.jsx`. Skip TypeScript scope and Typing rules.
- Services: add to the existing `src/services/api/<resource>.js`, or a new `.js` beside it.
- Same key factory (`queryKeys.js`), hook folders and naming. JS reference: `src/pages/SurveyBuilder/hooks/useUpdateLogoSurvey.js`.
- Tests are `.test.js(x)`, following `test-feature`.
- Verify: plain `npx eslint <changed files>`, no typecheck.

## Verify

Lint and rules: judge only the files this feature touched.

- **Lint** the changed files, never `npm run lint`:
  ```
  npx eslint --rule '{"@typescript-eslint/no-explicit-any":"error","@typescript-eslint/no-non-null-assertion":"error"}' <changed files or the feature folder>
  ```
- **Types:** full `npm run typecheck`, never filtered. For each error, check whether this feature caused it (compare with the base branch). Fix ours, report the rest.
- **Compile:** changed pages load in the dev server with no error overlay.
- **Tests:** if the feature already has tests, `npx vitest run --mode staging --maxWorkers=3 <feature>/tests`.
- **Rules:** read the diff against `CLAUDE.md` and `.claude/rules/`.
- **Nullability**, by hand, since `strict` is off: optional and paginated response values handled as absent (`?? 0`, not `a?.b > 1`); array indexes and `.find()` results treated as possibly missing; no index or comparison built from an optional value.
- **Dependency direction:** `grep -r "src/pages" src/services/api/<domain>` returns nothing.
- **States in the browser:** loading, empty, error, RTL, and deleting the last row on a page. Only when you can open the app.

Report only what you ran. Done when these are clean, existing tests pass, and `git status` shows added files, not `.js` → `.ts` renames.

## Finish

### Changelog

Add a block to `Changelog/<year>/Changelog-<Mon>.md` (`Sep`, `Oct`, … but `June` and `July` in full). A new month file starts with `# Changelog – <Month> <Year>`; otherwise append at the end. Ask for the release version and deployment date, never guess. The Jira ticket comes from the branch name (`PROJ-123-Location-Management` → `PROJ-123`).

```md
## Release Version: <v5.4.0>

**Deployment Date:** 2026-09-22

| Jira Ticket                                             | Summary                                          |
| ------------------------------------------------------- | ------------------------------------------------ |
| [PROJ-123](https://your-org.atlassian.net/browse/PROJ-123) | Location Manager |

---
```

One block per release, one row per ticket. Keep the angle brackets and the `---`. The summary is a short human title.

### PR summary

Print it in chat, ready to paste, based on `git diff` against the base branch. Leave out empty sections; no praise.

```md
## Summary
<1–3 sentences: what changed and why>

## Changes
- <grouped by area>

## Verification
- <checks run and their result>

## Flags
- <DS gaps, snapped tokens (old → new), legacy debt left in place, decisions for the reviewer>
```
