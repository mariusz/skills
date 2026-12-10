---
name: test-suite-audit
description: "Audit an existing test suite (unit, component, e2e) for tests that can't fail, tests pinned to implementation or markup, and mocks or stubs that disagree with the real API, then fix them and prove each rewrite catches the bug. Use when asked to review test quality, prune or harden tests, find tautological or brittle tests, or check that fakes match reality."
---

# Test suite audit

A test earns its place only if it fails when the behavior it names regresses, and only then. This skill finds the tests that break that rule, fixes them, and shows the fix works.

Read-only exploration first, edits second, proof last. Don't touch production code unless a finding is code that exists only to serve a test you're deleting. If the user asked for a review only, stop after step 3 and deliver the verified report.

## What to look for

### 1. Tautological: can't fail

| Tell | Example |
|------|---------|
| Expected value rebuilt from the code under test | `expect(list).toEqual(pages.filter(p => p.inSitemap))` when the code does the same filter; `posts.slice(0, LIMIT)` with `LIMIT` imported from production; `expect(text).toContain(formatDate(role))` |
| Property-test oracle that repeats the implementation | The oracle copies the same regex, bounds, or `new URL(x).hostname === host` check the code uses |
| Asserting what the mock returns | MSW handler only matches `/api/contact`, then the test asserts the request URL was `/api/contact` |
| Substring that's always present | `expect(html).toContain("disabled")` when the button's Tailwind classes include `disabled:opacity-50` |
| Re-checking a guard the code already enforced | Reader only returns keys matching `/^[a-f0-9]+$/`; test asserts the key matches it |
| Fixture fails for the wrong reason | An "expired cache" case whose cached item is also invalid, so it's rejected before expiry is ever checked |
| Test does the work itself | Calls `applySecurityHeaders(response)` directly to "prove" the middleware secures redirects |
| Status code from an unrelated path | "Rejects cross-site JSON" gets its 400 from body parsing; the origin header does nothing |
| Impossible input | Dispatching a bare `new Event("framework:navigate")` the framework never sends, to cover a fallback |

### 2. Structure-sensitive: pinned to the implementation

- Exact counts of internal things: `getAnimations()` length, number of times a link renders, call counts of helpers.
- DOM paths and internal hooks: `blockquote > footer > cite`, `[data-scroll-reveal]`, `nth-child`, internal class names.
- Test IDs where a role or label exists. Locating `name-input` by test id means a broken `<label for>` goes unnoticed. Prefer `getByLabel`, `getByRole(..., { name })`.
- Markup attributes asserted mid-journey (`type="email"`) when the journey itself is the behavior.
- Waiting on an internal flag (`data-hydrated="true"`) instead of the user-visible effect (button enabled).

### 3. Mocks that don't match reality

For every fake (vi.mock, MSW handler, `page.route`, fake KV, stubbed env, fake browser API), open the real module or endpoint and compare:

- **Fields:** does the fixture carry every field the real API always returns? A missing sort key (e.g. `syncedAt`) makes ordering untestable. An invented field (`excerpt`) tests a world that can't occur.
- **Values:** real data is monotonic, unique, or sorted where the fixture isn't (dates that repeat every N items).
- **Body and headers:** stub replies `"ok"` as text when the endpoint sends JSON with `Cache-Control: no-store`.
- **Error channel:** the failure the test watches for actually arrives where it listens. React 19 reports a hard hydration mismatch through `reportError`, which Playwright sees as `pageerror`, not `console`. A console-only listener misses the worst case.
- **Shape and timing:** sync vs async, `null` vs `undefined` on a miss, list cursors, event payloads.

Also note exact duplicates: two tests guarding the same behavior. Keep the stricter or cheaper one.

## Workflow

1. **Baseline.** Check `git status` (noting any pre-existing dirty files so you never clobber user work when restoring mutations). Run the in-scope test suite(s) and record baseline pass/fail counts. Read the repo's testing spec and any test-pruning guidance first; repo rules win over this skill.
2. **Partition.** When the suite is too large to read closely in one pass, split it into 3–5 cohesive slices by directory or layer (e.g. UI/components, core logic/lib, e2e/integration) and run one read-only auditor subagent per slice, in parallel, with the prompt below (or audit slice by slice if subagents aren't available). Audit a small suite yourself against the same brief.
3. **Verify every finding yourself.** Open the test and the production line it cites. Subagents are confident and sometimes wrong: a "pin the exact list" fix may omit items that exist. Run the rewritten test before trusting it.
4. **Fix.** In order of preference: rewrite against the behavior, fold into an existing test, delete. Use literals for expected values. Keep data-source imports (e.g. a registry of items) where the test means "every one of these"; drop logic imports (filters, formatters, limits).
5. **Prove the rewrites bite.** For each substantive rewrite, introduce a temporary targeted mutation in the production code (e.g. drop a guard or sort), run the test, confirm it fails, and revert only that temporary mutation (never run a blind `git checkout --` on a file that had pre-existing uncommitted edits). Confirm `git diff` on production files matches the pre-audit state.
6. **Run everything.** Touched tests, then the full unit suite, the lint/type gate, and the touched e2e specs.
7. **Tell flake from regression.** Failures in files you didn't touch, or only on a cold dev server's first run, aren't yours: rerun them in isolation and report them as such, with the numbers.
8. **Report** by category: what changed and why, what you verified, what you couldn't, and findings you left alone on purpose.

## Leave alone

- Oracles the repo's testing spec endorses (e.g. "agrees with the CSS number grammar"), even if they echo the implementation.
- Contract tests that guard two modules agreeing (client validation accepts exactly what the server accepts). The shared code is what keeps them in step today; the test is what keeps it that way.
- Deliberate lint-style guards (scanning source for a banned pattern) when they're the stated intent.
- Low-confidence, low-value findings. A smaller honest diff beats a large speculative one.

## Auditor prompt

Give each subagent its slice and this brief, adapted to the stack:

> READ-ONLY. Audit every test file under `<paths>`. For each test, open the production code it exercises and compare. Report tests that are (1) tautological — can't fail; expected value derived from the same logic or constant as the code; asserts what a mock returns; always-true assertions; (2) structure-sensitive — pins class names, DOM nesting, test IDs where a role or label exists, internal call order or counts; (3) mocks that don't match reality — a fake whose fields, values, headers, error channel, or timing differ from the real module or endpoint (read the real one to check). Also note exact duplicates. Only report a finding once you've read the production code and are confident. For each: file:line, test name, category, one or two sentences citing the production line that proves it, and a concrete fix (delete, or rewritten code). Rank by confidence, then list briefly what you checked and found fine.

## Done looks like

- Every remaining test would fail on a regression of the behavior it names, and only then.
- Every fake matches what the real thing sends.
- Each rewrite has been shown to fail against deliberately broken code.
- The final report (and PR body, if opening one) says which findings were fixed, which were left and why, and which failures were pre-existing flakes.
