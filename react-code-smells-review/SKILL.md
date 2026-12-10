---
name: react-code-smells-review
description: Use when reviewing React components — own code, AI-generated, or a PR diff — for maintainability anti-patterns. Checks for force-updates, direct DOM manipulation, props copied into state, misused uncontrolled inputs, render helpers or nested components, prop drilling, inheritance, duplicated/oversized components, too-many-props, and low cohesion.
---

Source: [React Code Smells](https://github.com/fabiosferreira/React-Code-Smells).

Walk every changed or generated component against each row below. For each real hit, quote `file:line` and the offending line(s), name the smell, and give a concrete diff — don't just flag "smells present." If the user asked for a review only, stop after reporting; if asked to fix, apply the edits and verify with typecheck/tests. Mark clean components clean instead of inventing hits.

## Checklist

| # | Smell | Symptom to look for | Why it matters & fix direction |
|---|-------|---------------------|--------------------------------|
| 1 | Force update | `window.location.reload()`, `forceUpdate()`, or dummy `useState`/`useReducer` counter (`setTick(t => t + 1)`) after a mutation | Throws away state or hides stale data behind a hack. Update React state or invalidate the query cache |
| 2 | Direct DOM manipulation | `document.createElement`, `.appendChild`, `.innerHTML`, `document.querySelector` mutating React-owned DOM | Second source of truth that the next render can silently overwrite. Render declaratively or use `createPortal` |
| 3 | Props copied into state | `useState(props.x)` or `this.state = { x: props.x }` that goes stale on parent updates — or `useEffect(() => setX(props.x), [props.x])` trying to patch it | Initializer runs once; syncing via `useEffect` causes a stale frame + cascading render. Derive during render, reset via `key`, lift state, or store only a draft override (`draft ?? props.x`) |
| 4 | Misused uncontrolled input | `<input ref={...} />` where the component needs reactive UI (live validation, dependent fields, reset) and mutates `ref.current.value`, or mixes `value` and `defaultValue` | React can't track changes cleanly. Switch to controlled `value`/`onChange` when UI reacts to the value |
| 5 | Render helpers / nested components | `const renderX = () => ...` / `renderX()` methods gluing separate UI pieces, or `function Inner() {}` defined inside a parent component | Helpers can't own hooks or be reused/memoized cleanly; nested component definitions get a new identity every render, unmounting and wiping child state. Extract to top-level components |
| 6 | Prop drilling | A prop passed through ≥2 components that never read it | Couples every hop to data it doesn't use. Prefer component composition (`children`/slots) first, or Context for cross-cutting state |
| 7 | Inheritance over composition | `class X extends Y` where `Y` is another component, `super.render()` | Changes to parent render or lifecycle silently break subclasses. Compose `<Y />` instead |
| 8 | Duplicated component | Multiple components sharing ~90% identical JSX/logic for the same UI primitive | Fixes land in only one copy. Merge behind a `variant` prop or slot |
| 9 | Too many props | Flat list of 7+ ungrouped props | Hard to read and call. Split responsibilities, use `children`/slots, or pass an existing cohesive domain object (avoid fresh inline wrapper literals that break memoization) |
| 10 | Large component | One component owns fetching, form state, list rendering, and modal logic together | Hard to reason about or test in isolation. Extract data/state hooks and focused child components |
| 11 | Large file | 300+ line file exporting multiple unrelated components | Hard to navigate; unrelated changes share one diff and blame history. Keep one primary component per file |
| 12 | Low cohesion | A component mixing unrelated concerns (e.g. auth session + cart totals) | Violates single responsibility and blocks reuse. Split per concern and compose |

Write fixes in the style the codebase already uses (function components and hooks, or classes).

## Leave alone

- **Legitimate `ref` imperative APIs:** `.focus()`, `.scrollIntoView()`, `getBoundingClientRect()`, media playback, and third-party imperative widgets (canvas, maps, charts).
- **Intentional initial-only props:** `useState(initialValue)` or `useState(defaultOpen)` explicitly meant as an initial seed.
- **Idiomatic uncontrolled forms:** `<input type="file" />`, submit-only forms reading `FormData` or React 19 `<form action={...}>`, and ref-based form libraries (`react-hook-form`).
- **Single-hop prop pass-through:** passing a prop through one thin wrapper doesn't justify Context.
- **Coincidental similarity:** two distinct domain components that happen to look alike today — avoid forcing a flag-heavy shared abstraction.
