---
name: ux-dusty-corners
description: "Find and spec the missing UX states (empty, loading, error, permission, interrupted flows) in a design, PRD, codebase, or live site. Use for edge cases, 'what happens when…', or a completeness review before build or handoff."
---

# UX dusty corners

Everything off the happy path gets built anyway, by whoever is coding at 6pm: a blank panel, a raw error string, a spinner that never stops. Those are the dusty corners. This skill finds them and specs each one so a designer, an engineer, or a coding agent can build it without guessing.

Two outputs: an **inventory** of the states that exist and how well each is covered, and a **definition** for each **gap**. Ground every claim in evidence from the source.

## Workflow

### 1. Fix the scope and gather the source

Read the real material rather than the user's summary of it. For each kind of source you have (Figma file, running app, codebase, PRD), read its section of `references/sources.md`: it says where states hide in that source and what counts as evidence.

Cover one flow thoroughly. When the scope holds more than one, pick the flow that serves the product's stated success metric (from a PRD or product doc), else a prototype flow's starting point, else the flow the frame numbering or navigation puts first. Ask the user only when nothing points to one.

Note the material's **maturity**, which sets depth for the rest of the run:
- **WIP** (explorations, placeholder copy): placeholder content ("Page title", "Lorem ipsum", grey boxes) is out of scope; say so.
- **Handoff** (meant to be built as is): placeholder content and inconsistencies between adjacent frames (a confirmation that echoes values the user didn't pick) are findings.

Weigh the product's stakes the same way: a payments flow earns more depth than an internal admin tool.

When the source points to another source (a PRD linked from a sticky note, a ticket, comments), read it if you can reach it, and otherwise list it as *not read*.

Done when you have named the flow and what you skipped, listed each source as read or not read, and noted the maturity, the states that already exist, the product's voice (from its existing copy), and the design system's patterns for empty, loading, error, and success (so definitions reuse them).

### 2. Find the state sources

States come from things that can vary, not from screens. Walk the happy path end to end and list each **state source**:

- **Data the UI displays**: lists, tables, feeds, counts, images, user-generated and third-party text. Each can be empty, loading, partial, huge, stale, or malformed.
- **Actions that call something**: submits, saves, deletes, uploads, payments, invites, actions an agent takes for the user. Each can be slow, fail, fail halfway, run twice, be abandoned, or cost something the user didn't confirm.
- **Inputs**: each can be blank, invalid, too long, pasted, autofilled, or in a script or locale you didn't design for.
- **Dependencies**: network, auth session, permissions and roles, plan limits, feature flags, third-party services, device capabilities, and the product's own code and assets (a chunk that fails to load, a component that throws).
- **The user's history**: first visit, returning, lapsed, mid-flow, switching devices.
- **The operator**: the person running the product, who needs to learn when a visitor's action failed (a lost lead, a failed payment).

Walk the transitions too: the moment after clicking Save, the second a list refreshes with old rows still showing, the instant a permission is revoked while a page is open. And check the flow as a whole: every input the outcome depends on is asked for, and every action with side effects is shown and confirmed before it runs. A missing step is a gap even when every screen has all its states.

Done when every screen, transition, and action in the flow has been walked and each thing on it that can vary is listed as a state source.

### 3. Sweep the catalog

Read `references/state-catalog.md` in full. Strike each section that cannot apply to this product at all, with a one-line reason (a product with no model features strikes §8). Walk every line of the remaining sections against the state sources it fits, asking: **can this happen, and what does the user see and do when it does?**

Classify each candidate state:

| Status | Meaning |
|--------|---------|
| Designed | A frame, component, or code path exists and is adequate |
| Inadequate | The product's own state exists but is wrong for this trigger: wrong copy (a validation problem shown as a server error), a recovery that doesn't work, information carried by color or opacity alone |
| Implied | Only a generic fallback covers it: framework default, browser error, blank area, console error, an unrelated frame that would be reused |
| Missing | Nothing handles it, including when a matching component variant exists in the library but isn't placed for this trigger |
| Not checked | It may apply, but the source can't show it (behavior in a static file, a backend you couldn't run) |

Missing, Inadequate, and Implied rows are the **gaps**; a generic fallback is where the raw error text and blank panels come from.

Tag the evidence for each row with how you know it: `[seen]` (observed on a frame or in the running product), `[mocked]` (observed after injecting the failure), `[code]` (read in code, not run), `[inferred]` (reasoned, not observed). Cite file and line, or a Figma node id. Before calling a state Missing, look where it could be hiding (another page, a hidden layer, a library variant); a false gap costs the whole report its trust.

Keep the inventory thin and specific. One row is one trigger with one recovery: group states that share a recovery, and split a row when its states recover differently. Keep a candidate only when something about this product makes it likely or makes its recovery particular.

Done when every catalog section is struck with a reason or walked line by line, and every candidate is classified with tagged evidence.

### 4. Prioritize

Rank each gap by its consequence for the user:

1. **Dead end**: the user can't proceed, loses their work, or triggers something costly or irreversible they didn't confirm (failed save with no retry, form wiped on error, expired session mid-checkout, a paid job created without a review step).
2. **Silent failure**: something went wrong and the UI says nothing or says success, to the user or to the operator.
3. **Confusing**: the UI is blank, misleading, or shows internals (empty table with no explanation, "undefined", an error code, a message that blames the wrong cause).
4. **Rough**: works but feels broken (layout jump, truncation with no way to read the rest).

Within a tier, rank by reach: every page or one page, every user or a segment, normal conditions or unusual ones. A first-run empty state hits every new user, so it outranks a rare 409 conflict. A tier can be empty.

Done when every gap has a tier and the gaps are in one ranked order.

### 5. Define each gap

Read `references/example-definition.md` before writing the first definition.

Write the full template for the three to five highest-ranked gaps, whatever their tier (up to ten for handoff material). Write the short form for the rest: Trigger, Copy, Recovery, and Accessibility, one line each. Reuse the existing components from step 1, and leave out a field that has nothing to say (Layout when nothing visual changes).

```markdown
### <screen>.<state>  (e.g. invoices.empty-first-run)

**Priority:** dead end | silent failure | confusing | rough
**Needs:** design work | product decision | engineering only (wire up an existing pattern)
**Trigger:** the exact condition, with thresholds (e.g. "request fails after 10s timeout or returns 5xx")
**Who sees it:** all users | role/plan/segment
**Layout:** what stays, what is replaced, what is disabled. Name the existing component.
**Copy:**
- Headline: …
- Body: … (what happened, in plain words; what the user can do next)
- Action label(s): …
**Recovery:** the primary action and where it leads, plus a fallback (contact support, go back, copy the text), so every state has a way forward.
**Behavior:** retry/backoff, whether it persists across reload, what is preserved (form values, scroll position, selection), timing (e.g. show the skeleton after 300ms to avoid flash)
**Accessibility:** announcement (`role="alert"` vs `role="status"`), where focus moves, information carried by text as well as color
**Open questions:** decisions that belong to product or engineering
```

Write copy in the product's voice from step 1. Say what happened in plain words, put the cause on the situation rather than the user, and say what to do next: "We couldn't save your changes. Check your connection and try again." Any reference code goes in secondary text, for support.

Write each definition to stand alone: it may be pasted into a ticket or handed to a coding agent by itself, so repeat the screen name and component references in each one.

Done when every gap has a definition in the form its rank calls for.

### 6. Deliver

Produce one document, in this order:

1. **Summary**: the scope and the flow chosen, the count of states by status, and the top gaps (up to five) in one line each.
2. **Inventory table**: `ID | State source | State | Status | Evidence | Priority`. The ID is the `<screen>.<state>` name its definition uses; Designed rows get an ID too.
3. **Definitions**: one block per gap, highest priority first.
4. **Not applicable / not checked**: catalog sections struck for the product, other ruled-out states grouped by catalog section with the reason, and what you couldn't verify or read.
5. **Open questions**: decisions needed from product, design, or engineering, each tied to the state ID it blocks.
6. **Next flow**: the flow you would review next, and why.

Write the document to the path the user names, else to a markdown file in the working directory with the summary in your reply. When you can't write files, put the whole document in the reply. When the user hands over a PRD or spec to extend, write the states into it in its own format instead.

Done when every gap's ID appears in both the inventory and the definitions, and the document is where the user can open it.
