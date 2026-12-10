---
name: react-code-smells-review
description: Use when reviewing React components — own code, AI-generated, or a PR diff — for maintainability anti-patterns. Checks for force-updates, direct DOM manipulation, props copied into state, uncontrolled inputs, JSX split across render helpers, prop drilling, inheritance, duplicated/oversized components, too-many-props, and low cohesion.
---

Source: [React Code Smells](https://github.com/fabiosferreira/React-Code-Smells).

Walk every changed or generated component against each row below. For each hit, quote the offending line(s), name the smell, and give the fix — don't just flag "smells present," land on a concrete diff.

## Checklist

| # | Smell | Symptom to grep for | Why it matters |
|---|-------|----------------------|----------------|
| 1 | Force update | `window.location.reload()`, `forceUpdate()` after a mutation | Throws away state that should drive a re-render, refetches from scratch, loses local state, flashes the UI |
| 2 | Direct DOM manipulation | `document.createElement`, `.appendChild`, `document.querySelector` inside a component | A second source of truth; the next render can clobber the manual change. Use a portal or a ref |
| 3 | Props copied into state | `this.state = { x: props.x }` or `useState(props.x)` | The initializer runs once, so the child keeps a stale copy when the parent updates |
| 4 | Uncontrolled input | `<input ref={...} />` with no `value`/`onChange` | React can't see the value, so it can't validate per keystroke, disable submit, or reset the field |
| 5 | JSX outside render | Methods named `renderX()` called from `render()` | Each helper is a separate component that can't be reused, tested, or memoized on its own |
| 6 | Prop drilling | A prop passed through ≥2 components that never read it | Couples every hop to data it doesn't use; renaming a field means editing each one. Pass the consumer as children, or use context |
| 7 | Inheritance over composition | `class X extends Y` where Y is another component, `super.render()` | A change to the parent's render or lifecycle silently breaks subclasses |
| 8 | Duplicated component | Two components whose JSX/logic differ only in a few values | Every fix has to land twice, and reviewers catch only one copy. Merge behind a prop |
| 9 | Too many props | A component with 7+ individual (non-grouped) props | Hard to call and read; usually 2–3 logical groups that belong together |
| 10 | Large component | One component owns fetching, form state, list rendering, and modal logic together | Can't be tested in isolation. Split by responsibility (a data hook, a list, a modal) and compose |
| 11 | Large file | A file exporting multiple unrelated components, 300+ lines | Hard to navigate; unrelated changes share one diff and blame history |
| 12 | Low cohesion | A component mixing unrelated concerns (e.g. auth state + cart total) | A change to one concern risks the other, and neither part can be reused alone |

Write fixes in the style the codebase already uses (function components and hooks, or classes).
