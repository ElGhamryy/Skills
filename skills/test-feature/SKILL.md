---
name: test-feature
description: Write unit tests for a feature, page, component, or hook in this React + Vite frontend using Vitest and React Testing Library. Use whenever the user asks to "write tests for X", "add unit tests", "test this feature/component/hook", wants to increase test coverage for a folder, or just finished building a feature that has no tests yet. Follows this repo's Vitest/RTL conventions (vi.mock) and organizes every feature's tests in a single flat tests/ directory at the feature root (no subfolders) rather than colocating them.
---

# Test Feature

Stack and code conventions live in `CLAUDE.md` — this skill only covers the testing workflow. Test stack: **Vitest** (`globals: true`, `environment: jsdom`) + **React Testing Library** + `@testing-library/jest-dom` + `@testing-library/user-event`. No MSW in this repo — dependencies are mocked directly with `vi.mock`.

## Scope

Test only at **agreed seams**: the public interfaces where behavior is observed without reaching inside (a page, a key component, a hook other files call, a slice).

- If no seams were agreed, list them first, each with one line on what it catches and what it misses, and wait for the user's OK before writing any test.
- Internal helpers are tested through their seam, not with their own test file, unless the helper is itself a seam.
- A seam is a module with its own file, so the test is still named after that file.

Skip seams that already have a test file. Extend an existing test file only to cover new behavior added to it; don't duplicate coverage that's already there. If the user names specific file(s), scope to just those.

## Workflow

1. **Seams.** Take the agreed seams (see Scope) and check which already have a test file (`*.test.js(x)`, or `*.test.ts(x)` for a TypeScript feature) — colocated, in a sibling `__tests__/` folder, or in the feature's `tests/` directory. Build the list of what actually needs tests.
2. **Put the tests in the feature's flat `tests/` folder**, named after the source file they cover. The rules are in [`.claude/rules/feature-structure.md`](../../rules/feature-structure.md#tests).
3. **Read the source file fully before writing its test.** Identify: its external dependencies (hooks, API calls, Redux, i18n, feedback — the DS `alert` singleton in new code, `useHandleSnackBar` in legacy — router), its conditional branches (loading/empty/error/disabled states), and any business logic (validation, limits, calculations) worth exercising with edge-case inputs.
4. **Write the test** — see conventions below.
5. **Run it**: `npx vitest run --mode staging --maxWorkers=3 <path-to-test-file>`. Fix failures by reading the actual component/hook behavior, not by loosening assertions to match whatever happened to run — a passing test that doesn't verify real behavior is worse than no test.
6. **Report** bugs the tests exposed, what got covered and, importantly, what didn't (e.g. a branch that's hard to reach, a dependency too entangled to mock cleanly) — don't silently skip coverage gaps.

## Conventions

**TypeScript features (typed test doubles)** — tests meet the same bar as source:
- Import `describe`/`it`/`expect`/`vi` from `vitest` plus `@testing-library/jest-dom/vitest`. `tsconfig.json` declares no test globals, so implicit globals fail typecheck and CI.
- Reach mocks with `vi.mocked(fn)`, never `(fn as any)`. Partial mocks use `importOriginal<typeof import("src/design-system")>()` so the kept exports stay typed.
- Build test data with a fixture factory, `makeThing(overrides: Partial<Thing> = {}): Thing`, in `tests/fixtures.ts`. `as unknown as Thing` is banned. Reference: `locationManagerPage/tests/fixtures.ts`.
- Assert query keys against the key factory (`featureKeys.managed.all()`), never a hardcoded string.
- A deliberately invalid value gets a comment on its line. Use `@ts-expect-error` only where the repo config really errors; under `strict: false` a `null` for a `boolean` does not, and the directive becomes `TS2578`.

**Mocking** — the mocking level is set per feature in the approved plan (ask if it is missing). Under both levels, never mock a module inside the seam under test, and never mock React Query or Axios internals.
- **Level A, own hooks:** mock the custom hooks a component calls (`vi.mock("../hooks/useX")`, then `useX.mockReturnValue(...)` per test/`beforeEach`).
- **Level B, services:** mock the `src/services/api` modules the feature calls and render inside a real `QueryClientProvider` (fresh client per test, `retry: false`), so the feature's own queries, mutations and hooks run for real.

Always mocked, at either level:
- Mock `react-redux` directly when a component reads/dispatches: `vi.mock("react-redux", () => ({ useDispatch: () => vi.fn(), useSelector: () => ({...}) }))`.
- Mock i18n via `useSafeTranslation` (return the key as the translated string, so assertions can match on keys).
- Mock feedback and any API service modules imported directly. New code calls the DS `alert` **singleton**, not a hook, so mock the module: `vi.mock("src/design-system", async (importOriginal) => ({ ...(await importOriginal()), alert: { success: vi.fn(), error: vi.fn(), show: vi.fn() } }))` — spreading the original keeps every real component in place, since the barrel exports the whole DS. Legacy features still using `useHandleSnackBar` are mocked as a hook.
- Reset mocks in `beforeEach` with `vi.clearAllMocks()`, then set default `mockReturnValue`s there so individual tests only override what they need to change.

**Querying DS components** — query by role, accessible name, label, visible text, or a consumer-set `id`/`data-*`, never `.Mui*` or hashed class names (see `.claude/rules/design-system.md`).

**Names** — a test title says what the user or caller sees, not how the code does it ("shows the empty state when there are no locations", not "calls setRows with []").

**Structure** — nest `describe` blocks by scenario/feature area (e.g. `describe("Update option")`, `describe("Form validation")`), not by function name. Prefer `screen.getByText`/`getByDisplayValue`/`getByRole` queries over test IDs unless the element has no accessible text. Use `fireEvent` for simple interactions already established in this codebase; `userEvent` is available for more realistic multi-step interactions.

**What to cover, per file type:**

| File type | Cover |
|---|---|
| Component | Renders with expected content/props; each conditional branch (loading, empty, error, disabled, permission-gated); user interactions and their resulting state/UI changes; anything that calls a mutation/handler gets a test asserting it's called with the right arguments. |
| Hook | Initial return shape; state transitions across calls (`renderHook` + `act`); parameter variations; error/edge-case inputs (nulls, boundary values, invalid combinations) and what the hook does with them — don't just test the happy path. |
| Pure function/util | Table of input → expected output, including boundary and invalid inputs. |
| Redux slice | Each action/reducer case; selector outputs against representative state shapes. |

## Be critical: try to break the code

Write tests as an adversary, not a confirmer. Before the happy path, read the source and list how it can fail, then test those first:

- Empty, `null`/`undefined`, zero, one, and many items; the last row on a page; out-of-range pages.
- Loading, error, and permission-denied states, and a request that fails after a success.
- Double clicks, a handler fired while a mutation is pending, stale state after a prop change.
- Wrong order, duplicates, very long text, and RTL/Arabic where the logic branches on language.
- Every `?.` or `||` fallback in the source: feed the missing value and check the output is sane.

If the code mishandles one of these, that is a bug: report it to the user, do not shape the test around it.

**Prove each test can fail.** After it passes, break the behaviour it names (flip a condition, remove the handler call) and rerun; revert after. A test that stays green is rewritten or deleted. Never loosen an assertion, add `.skip`, or lower a threshold to get green.

**Icons:** assert the accessible name or role where the icon carries meaning, not the SVG.

## Every test must earn its place

Before writing a test, name the regression it would catch; if you can't, don't write it. **Fewer, sharper tests** beat one per line of code: a component with three meaningful behaviors needs three good tests, not ten.

## Anti-patterns to avoid

- **Don't test implementation details.** Asserting on an internal variable name or exact internal call sequence breaks on harmless refactors and proves nothing about behavior. Assert on rendered output, called side effects, and return values instead.
- **Don't over-mock.** If every dependency down to the DOM is mocked, the test just checks that your mocks return what you told them to. Mock only what's outside the unit under test.
- **Don't test the mock, not the code.** If a test's only assertion is "the function I mocked was called" and the mock's return value is hardcoded with nothing derived from real logic, it's verifying your test setup, not the component. Assert on what the component *does* with the result.
- **Don't test the framework/library, not your code.** A test that checks a DS `Button` renders, or that a native browser API behaves as documented, is testing someone else's already-tested code. The design system has its own suite under `src/design-system/**` — its chrome (padding, radius, colour, hover/disabled states) is covered there, so a feature test asserting a DS component's appearance is both redundant and a false alarm waiting to happen. Only test the logic and wiring you actually wrote.

  **Two carve-outs that ARE your code**, both learned from real defects:
  - **The contract bridge.** Where a DS API differs from what the call site used to expect, the adapter is yours. DS `Tabs`/`ButtonGroup` emit `onChange(value)` where MUI emitted `(event, value)`; assert your handler receives the **value** and writes the right state. A handler reading the wrong parameter silently no-ops and no appearance test will catch it.
  - **The rendered element, where accessibility depends on it.** DS `Typography` picks its tag from `variant` unless `as` overrides it, so a metric styled `h2-semibold` ships as an `<h2>` — visually identical to the `<p>` it replaced, which is exactly why review missed it. Where a tag or ARIA state carries meaning, assert it: `expect(screen.getByText("42").tagName).toBe("P")`, or `getByRole("button", { expanded: false })` over a chevron's rotation.
- **Don't write tautological tests.** If the expected value is worked out the way the code works it out (`expect(total(items)).toBe(items.reduce(...))`), the test can never fail. Expected values come from an independent source: a literal, a worked example, `TEST_CASES.md`, the Jira ticket.
- **Don't assert on call counts or call order** of your own code. Asserting the payload sent to a mocked boundary (an API service, `alert`, a handler prop) is fine; asserting how many times an internal function ran is not.
- **Don't write near-duplicate tests.** Multiple tests that exercise the exact same branch with cosmetically different input (e.g. `"foo"` vs `"bar"` when neither value affects control flow) add maintenance cost with no added protection. One representative case per distinct behavior is enough; only add more when different inputs genuinely take different paths.
- **Don't assert the trivially true.** `expect(component).toBeDefined()` or checking a static heading renders on a page with no conditional logic doesn't protect against any realistic regression — skip it unless that render path has actual branching behind it.
- **A structural CSS invariant can be guarded in a test, and sometimes should be.** jsdom applies no stylesheet, so a rendered-appearance assertion is impossible — but reading the `.scss` as text and asserting on it is how `src/design-system` guards its own load-bearing selectors, and it works. Reach for it only where a wrong selector is silent and expensive: the DS `Accordion` shipped `.itemOpen .chevron` as a descendant selector, so every nested accordion's chevron mirrored its ancestor's state instead of its own. A guard asserting no state selector uses a bare descendant combinator now fails if that regresses. Don't use this to pin ordinary values — a test asserting `padding: 8px` just duplicates the stylesheet and breaks on every legitimate change.
- **Don't write snapshot-only tests.** A snapshot that nobody reads on failure just gets blindly updated — prefer explicit assertions on the specific content/behavior that matters.
