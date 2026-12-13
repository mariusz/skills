---
name: test-suite-audit
description: Audit, prune or harden unit, component and end-to-end suites. Find tautological tests that can't fail, brittle assertions and duplicates. Check whether fakes match reality and prove rewrites catch regressions.
---

Read project testing and pruning guidance first. Record dirty files and baseline results for the scoped suites. For large suites work in cohesive slices. Compare each test with the production path it exercises.

## What could pass or fail for the wrong reason?

- **Tautologies and false passes.** Look for expected values rebuilt with production logic, assertions guaranteed by a mock, helpers called directly to prove integration, impossible inputs and fixtures rejected by an earlier guard. A 400 alone can't tell you which validation failed. A class like `disabled:opacity-50` can satisfy a substring check on an enabled button.
- **Implementation coupling.** Question internal counts, call order, classes, DOM nesting and readiness flags. Prefer roles and accessible names to test IDs where labels matter. Wait for the user-visible effect.
- **Unrealistic doubles.** Compare every fake with the actual module or endpoint. Check required and invented fields, ordering and uniqueness, headers and body, miss values, pagination, event payloads, timing and where errors surface. A console listener can miss a page error.
- **Duplicates.** Confirm identical coverage before keeping the stricter or cheaper case.

Respect deliberate contract checks, source guards and project-approved oracles. Skip speculative changes.

## Report or repair

Verify each finding against both files. Cite test name, file:line, category, production evidence, the regression missed or false alarm and a concrete fix. For review only, stop here and include coverage and baseline limitations.

When fixing, prefer a behavioral rewrite, then folding into existing coverage, then deletion. Use independent expected values. Keep data-source imports such as a registry when testing every entry. Never build expected values with production logic such as filters, formatters or limits. Limit permanent production edits to authorized cleanup of code used solely by deleted tests.

For each substantive rewrite, confirm it passes, temporarily break the specific production behavior and confirm the test fails for that reason. Undo only your mutation, check the production diff against the prior state and rerun. If unsafe or blocked, report the missing proof.

Run touched tests, full unit suite, lint, type checks and affected end-to-end specs. Isolate unexpected failures and compare with baseline before attributing flakes. Report changes and deferred findings by category, mutation results, pass/fail counts and unverified scope.
