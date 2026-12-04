# Feature Structure

Where files go and how a feature folder is organised. This file is the only place that rule lives. Skills link here and do not restate it.

The model feature is `src/pages/settings/pages/locationManagerPage/`. Older features are flatter (for example a single `hooks/` folder). Match this file for new work, and do not reorganise old features.

## Where things live

| Concern | Location |
|---|---|
| Page (top-level route) | `src/pages/<Area>/<Feature>/Index.tsx` plus colocated subfolders. `Index.jsx` for a JavaScript feature. |
| Reusable component | `src/components/<ComponentName>/` |
| Shared building blocks | `src/shared/` |
| Global hook (used by many features) | `src/hooks/useXxx` |
| Redux state | A Redux Toolkit slice (`createSlice`) in `src/utils/redux/features/<Name>/<Name>Slice.js`, added to the `reducer` map in `src/utils/redux/store/store.js` |
| API endpoints (Axios) | `src/services/api/<domain>/<domain>.ts` plus sibling `<area>.types.ts` files. Legacy services are `src/services/api/<resource>.js`. |
| Route | `src/router/routes/<area>Routes.js` |
| Styles | A `.scss` file next to the component, imported by it |
| Translations | `src/translation/` |

Colocate everything inside the feature folder. Promote to `src/components/` or `src/shared/` only when a second feature needs it.

## The feature folder

```
src/pages/<Area>/<Feature>/
  Index.tsx                  # page entry; imports the feature .scss
  <feature>.scss
  queryKeys.ts               # key factory and mutation keys
  types/<feature>.types.ts   # UI shapes; re-exports the wire types its consumers use
  helpers/constants.ts       # shared constants, paths, error maps; other helpers by name
  queries/                   # hooks that call useQuery / useInfiniteQuery
  mutations/                 # hooks that call useMutation
  hooks/                     # everything else
  components/<Name>/<Name>.tsx + <name>.scss
  tests/                     # flat, one file per source file
  docs/                      # Overview, Architecture, BusinessRequirements
  <subFeature>/              # one screen of a multi-screen feature
    <SubFeature>Page.tsx
    <subFeature>.scss
    components/  queries/  mutations/  hooks/  helpers/  types/
```

- **A feature with several screens gets one folder per screen.** Each has the same shape as the root. The root holds only what two or more screens share: `queryKeys.ts`, constants, types, shared hooks and shared queries.
- **A single-screen feature skips the sub-feature level** and puts everything at the root.
- **Create a folder only when it has something to hold.** `StatusChip` has no stylesheet, so it has none.

### Naming

- Page entry is `Index.tsx` with a capital `I`. A screen is `<SubFeature>Page.tsx`.
- A component is a PascalCase folder with a PascalCase file inside (`LocationsTable/LocationsTable.tsx`) and a camelCase stylesheet (`locationsTable.scss`).
- A types file is named by its area, `<area>.types.ts`, never a bare `types.ts` (except one component's own props file).
- A hook is `useXxx`: `useGetXxx`, `useCreateXxx`, `useUpdateXxx`, `useDeleteXxx`, `useExportXxx`.

## Three hook folders, split by primitive

A feature's hooks never share one folder. Split them by **what the hook calls**, not what it is named:

- `queries/` holds every hook whose body calls `useQuery` or `useInfiniteQuery`.
- `mutations/` holds every hook whose body calls `useMutation`.
- `hooks/` holds everything else: composite and orchestration hooks, `useQueryClient`-only hooks, feature flags, form and handler hooks.

**The primitive decides, never the name.** `useSyncManagedLocations` is a `useMutation` (fired on demand, not cached), so it lives in `mutations/`. A `useGet*` name on a mutation is correct there and worth a one-line comment saying why.

**`useQueryClient` alone is not a query.** A hook that only invalidates or reads the cache is orchestration and belongs in `hooks/`. See `locationManagerPage/hooks/useHandleLocationManagerError.ts`.

**No barrel files** (see [frontend-conventions.md](frontend-conventions.md)). Import a hook by its own path. An `index.ts` per folder only hides which primitive you are reaching for.

## Tests

- All of a feature's tests sit directly inside one flat `tests/` folder at the feature root. No subfolders, no `__tests__/`, no test files beside the source.
- Name each test after the source file it covers: `components/LocationsTable/LocationsTable.tsx` has `tests/LocationsTable.test.tsx`.
- If two source files in different folders share a name, prefix the test with the parent folder. Do not bring subfolders back.
- Why: the source tree stays free of test files, and the whole test surface can be browsed in one place.

## Inside a component file

Organise non-trivial component files into labelled `//#region <Name>` and `//#endregion` blocks so each concern is scannable and collapsible.

- Only region what earns it. Small components need none; add regions as a file grows past a scannable size.
- Rename regions to fit the feature, and keep the coarse order: state, derived values, queries, handlers, setup, effects, JSX.
- If a ref or value's purpose cannot be made clear by its name, give it a one-line comment saying why it exists, not how it works.
- Reference: `src/pages/socialListing/QuickSearch/ResultsPage/QuickSearchResultsPage.jsx`.

## Where types live

- **Wire types belong to the service:** `src/services/api/<domain>/<area>.types.ts` (request params, response bodies, payloads). Split by endpoint group once a file passes about 150 lines.
- **UI types belong to the feature:** `<feature>/types/<feature>.types.ts`, which re-exports the wire types its consumers use. A sub-feature gets its own `types/` folder.
- **Imports point from a page into `src/services/`, never back.** A service file that imports from `src/pages/` is a defect; move the type.
- **Name a types file by its area**, never a bare `types.ts`, except one component's own props file beside it.
- Props used by one component stay in that component's file. Promote a type out of the feature only when a second feature needs it.

## Elsewhere

- What `docs/` contains and how it is generated: the `document-feature` skill.
