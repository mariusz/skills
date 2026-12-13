---
name: react-code-smells-review
description: Review React components, AI-generated code or PR diffs for maintainability problems in state, rendering and component boundaries.
---

Check every in-scope component against these [React code smells](https://github.com/fabiosferreira/React-Code-Smells). Report concrete consequences. Treat counts as review cues, never automatic findings.

## State and rendering

- Reloads, force updates or dummy counters after mutations can mask stale data. Update state or invalidate the query.
- Replace direct writes to React-owned DOM with rendering or portals. Keep imperative focus, scrolling, measurements, media and widget APIs.
- Copied props can drift, even with effect-based syncing. Derive during render, lift state, key resets or store draft overrides. Preserve intentional initial values.
- Check mixed controlled/uncontrolled inputs and ref writes that bypass reactive validation or dependent UI. Leave file inputs, submit-only forms and ref-based form libraries alone.
- Nested component definitions remount children and lose state. Extract stable top-level components. Extract ordinary render helpers only when they hide independent responsibilities or need hooks.

## Component boundaries

- When two or more intermediaries only forward a prop, try slots or children first. Reserve context for cross-cutting state.
- Compose components instead of inheriting another component's rendering or lifecycle.
- Consolidate near-identical implementations of one primitive with variants or slots. Keep coincidentally similar domain components separate.
- For seven or more unrelated props, look for split responsibilities or existing cohesive objects. Fresh wrapper objects can defeat memoization.
- Separate unrelated concerns and extract focused hooks or children when data, form and modal logic are tangled. Check files over 300 lines for unrelated exports.

For each finding cite file:line, quote the offending code, name the smell, explain the impact and give a concrete diff in the project's style. Identify clean components. Edit only when asked to fix, then run type checks and tests.
