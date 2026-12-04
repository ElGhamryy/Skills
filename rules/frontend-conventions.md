# Frontend Conventions

## Code Style

- Always use optional chaining `?.` for potentially-undefined access and calls (e.g. `list?.map?.()`, `str?.toLowerCase?.()`).
- Always give `Object.*` static methods (`keys`, `values`, `entries`, `hasOwn`, `fromEntries`, …) a fallback argument; they throw on `null`/`undefined` (e.g. `Object.keys(obj || {})`, `Object.fromEntries(list || [])`).
- Use arrow function expressions assigned to `const` (e.g. `const toggle = () => ...`), not function declarations.
- Name event handlers with the `handleX` prefix (e.g. `handleClick`), not `onX`.
- Do not rename props when passing them through.
- Never use barrel exports. Do not create an `index.ts`/`index.js` that re-exports other files, and import every module by its own file path. This includes type-only barrels (`export type { … }`). The one exception is the design system barrel (`src/design-system`).
- Use descriptive variable and function names.
- The best comments are the ones you don't write: code should be self-explanatory. Use clear names and simple structure instead of a comment.
- Comment only when absolutely necessary: something the code truly cannot say. The default is no comment.
- When a comment is necessary: one line, two at most. Never narrate mechanism, migration history, or rationale.
- Apply KISS, DRY, and SOLID. Prefer simple, readable code; do not over-engineer.
- No magic values: name every meaningful number or string as a `const` (`MAX_KEYWORDS = 50`).
- A constant earns a place in a shared `constants` file only if it is large (a long list, a config map, a lookup table) or used by more than one file. A small single-use value stays in the file that uses it, declared above the component or hook.
- The same rule covers helpers, option lists and local types: a shared `helpers` file holds only what two or more files import. Single-consumer code stays in the file that uses it, even at 25 lines, and a one-line `map` is inlined, not named.
- Do not transform API data on the way to the UI. Render the field the endpoint returned: no `String()` or `Number()` round-trips to suit a component, no `||` fallback that invents a display value from another field (an id standing in for a missing name), no composite stitched from two fields unless the design asks for it. If a field is absent, render nothing.

## Design system

All design system rules live in [design-system.md](design-system.md). Read it before you write UI.

## Styling

- Style with SCSS classes applied via `className`, defined in `.scss` files and imported.
- Do not use inline styles.
- Do not use the MUI `sx` prop. DS components don't accept it at all, so this only bites in surviving MUI code — don't add new ones there either.
- Use single-dash kebab-case class names (`class-name`).
- Do not use underscores (`class__name`) or double-dashes (`class--name`) in class names.
- NEVER use `!important`. Win the cascade with your own unique class names, or restructure the markup so the override is not needed.
  - Never use it to beat a DS component's styling, and see "Global CSS you cannot beat" in [design-system.md](design-system.md) for the one app-global case.

- **Directional layout uses logical properties, not a mirrored copy.** Write `padding-inline`, `margin-inline-start/end`, `border-inline-start`, `inset-inline-*` — never `left`/`right`/`margin-left`/`padding-right` followed by an `@include ar` block that flips them. One rule then covers both directions. This is the design system's own mandated strategy (`src/design-system/agent/CLAUDE.md` § RTL strategy), and it's what replaced the legacy pattern during migration. The one sanctioned exception is `transform: translate(±N, …)` for an animated thumb, which does need an explicit `[dir="rtl"]` rule with the value negated.
  - ~330 existing stylesheets still use the `@include ar` / `html[lang="ar"] &` flip (the mixin lives in `src/styles/mixins.scss`). That's legacy, not a target to match, and not something to go migrate — just don't add more.

- Never write a `.Mui*` selector in new SCSS. See [design-system.md](design-system.md).

## Components & Accessibility

- Do not duplicate JSX for repeated elements. Declare an array of config objects (icon, label, value, id key, ...) and map over it in the render.
- NEVER use the array index as a React `key`, and never a value derived from it (``key={`${index}-${list?.length}`}``). An index key binds a component's state to a position, so inserting, removing, or reordering leaves the previous item's state — and any state inside child components — attached to the wrong data. Key on stable identity already present in the data: the item's `id` when it has one, otherwise its own value. Do not generate ids (`uuid` and friends) just to satisfy a key. If an item genuinely carries neither — no `id`, and a value that mutates while editing — document the exception in a comment on the `key` line.
- Add accessibility features on interactive elements: `tabIndex`, `aria-label`, and keyboard handlers where relevant.
- A `useEffect` that starts a timer, listener, socket or subscription returns a cleanup.
- Render conditionally with a ternary, not `&&` (`count && <X />` renders `0`).
- Images get an `alt` (`alt=""` if decorative) and a fallback if they fail to load.

## Edge Cases

### Paginated lists

- Deleting the last row on a page must step back one page. Never leave the user on an emptied or out-of-range page. Detect it from the current page's rows, not the total count: `rows?.length === 1 && page > 1`. On page 1 do nothing extra — the refetch renders the empty state. Out-of-range is not cosmetic: the API rejects it (e.g. `WRONG_PAGE_PARAMS`) and the page can render NotFound. This applies to bulk delete too — if every row on the page went, step back.
- When the page lives in a URL param, navigate to `page - 1` and let the list refetch from the new param (reference: `OptionsDropDown.jsx` → `handleAcceptDeleteModal`):

```js
if (rows?.length === 1) {
  const currentPage = Number(searchParams?.get("page"));
  if (currentPage > 1) {
    searchParams?.set("page", currentPage - 1);
    navigate({ search: searchParams?.toString() });
  }
}
```

- When the page lives in React state, invalidate but skip the refetch of the page you are leaving — `refetchType: "none"` matters, without it the out-of-range page fires one wasted request before the clamp lands (reference: `ManagedLocationsList.tsx` → `handleDeleteSuccess`):

```ts
const isPageEmptied = rows?.length === 1 && page > 1;
queryClient.invalidateQueries({
  queryKey: [LIST_QUERY_KEY],
  refetchType: isPageEmptied ? "none" : "active",
});
if (isPageEmptied) setPage(page - 1);
```

- A search, sort or filter change resets the page to 1.

### Request traps

A page or list that loads data must hold against these three. They hide behind loaders, so check each on purpose.

- **Double requests.** One user action (load, search, filter, sort, page, re-apply) sends one request.
- **Late answers.** When the user acts again before the first answer lands, the older answer never replaces the newer rows or pager. Put every input in the React Query key, so the key decides which answer shows.
- **Stale data.** Rows from another page, filter or search are never shown as the current result, a cached page refreshes, and an error state keeps or drops rows on purpose, not by accident.

In a refactor, production is the reference: a request count or a late-answer result that differs from it is a finding.

### Search, filters and pagination (optional)

- For better UX, suggest keeping a page-level list's search text, filter values and page number in the URL query string (`useSearchParams`). A refresh, a shared link or the back button then brings back the same view. This is optional: suggest it and let the user decide.
- A list inside a dialog, drawer or side panel keeps its search, filters and page in React state.

When the URL holds them:

- The URL is the only copy. Read each value from `searchParams` at render. Never copy it into `useState` or keep the two in sync with an effect. The one exception is the search box text while the user types: keep it local, debounce it, then write it to the URL.
- Put every URL value in the React Query key, so a URL change refetches the list.
- Write typed search with `{ replace: true }`, so each keystroke does not add a history entry. Filter, sort and page clicks push, so Back undoes them one at a time.
- Copy the current params, change only your keys, and keep any other params on the page.
- Leave default values out of the URL. When a filter is cleared, delete its key.
- Treat URL values as user input. If a value is not allowed (an unknown option, a page that is not a positive number), use the default.
- A multi-select filter uses repeated keys (`?status=a&status=b`), read with `getAll`.
- Resetting the page on a search, sort or filter change, and stepping back after a delete: see "Paginated lists".
