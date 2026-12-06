---
name: ux-dusty-corners
description: "Find and define UX states missing from a design, PRD, codebase, or live site: empty, loading, error, offline, permission, first-run, overflow, interrupted flows. Use for edge cases, 'what happens when…', or completeness review before build or handoff, even when 'states' is never said."
---

# UX dusty corners

Everything off the happy path gets built anyway, by whoever is coding at 6pm: a blank panel, a raw error string, a spinner that never stops. This skill finds those dusty corners before they ship and defines each one so a designer, an engineer, or a coding agent can build it without guessing.

Two outputs: an **inventory** (what states exist and which are covered) and **definitions** (a short spec for each gap). Ground every claim in evidence from the source; label each assumption as an assumption.

## Workflow

### 1. Fix the scope and gather the source

Identify what is being reviewed: a single screen, a flow, a component, a PRD, or a whole feature. Read the real material instead of working from the user's summary. Read the section of `references/sources.md` for each kind of source you have (Figma file, running app, codebase, PRD); it says how to gather evidence from it cheaply.

If the scope is larger than one flow, pick one and cover it thoroughly: the flow that serves the product's stated success metric (from a PRD or product doc), else a prototype flow's starting point, else the flow the frame numbering or navigation puts first. Declare the pick in the summary, list what you skipped, and offer the next flow at the end. Ask first only when nothing points to a primary flow.

Note which states already exist as separate frames, components, or branches. Note the product's voice by reading existing copy, and the design system's existing patterns (empty-state component, toast, inline error, skeleton) so new definitions reuse them.

Note the material's maturity: **WIP** (explorations, placeholder copy) or **handoff** (meant to be built as is). In WIP material, placeholder content ("Page title", "Lorem ipsum", grey boxes) is out of scope; say so. In handoff material, placeholder content and inconsistencies between adjacent frames (a confirmation that echoes values the user didn't pick) are findings.

When the source points to another source (a PRD linked from a sticky note, a ticket, Figma comments), read it if you can reach it. If you can't, list it as *not read* and mark the open questions it may answer.

Done when the scope and the chosen flow are named, each source you read or couldn't read is listed, and the maturity, existing states, voice, and design-system patterns are noted.

### 2. Find the state sources

States don't come from screens, they come from things that can vary. Walk the happy path end to end and list every one of these:

- **Data the UI displays**: lists, tables, feeds, counts, images, user-generated and third-party text. Each can be empty, loading, partial, huge, stale, or malformed.
- **Actions that call something**: submits, saves, deletes, uploads, payments, invites, actions an agent takes for the user. Each can be slow, fail, fail halfway, run twice, be abandoned, or cost something the user didn't confirm.
- **Inputs**: each can be blank, invalid, too long, pasted, autofilled, or in a script or locale you didn't design for.
- **Dependencies**: network, auth session, permissions and roles, plan limits, feature flags, third-party services, device capabilities, and the product's own code and assets (a chunk that fails to load, a component that throws).
- **The user's history**: first visit, returning, lapsed, mid-flow, switching devices.
- **The operator**: the person who runs the product and needs to learn when a visitor's action failed (a lost lead, a failed payment).

While walking, also check the flow itself: is every input the outcome depends on actually asked for, and does the user see and confirm each action with side effects before it happens? A missing step is a gap even when every screen has all its states.

This list is what makes the audit specific to the product. A generic checklist applied without it produces generic findings.

### 3. Sweep the catalog

Read `references/state-catalog.md` in full. First, strike at product level each catalog section that cannot apply to this product at all, with a one-line reason (an internal tool with no AI features strikes §8). Then, for each remaining section, walk its lines against the state sources they fit and ask: **can this happen, and what does the user see and do when it does?**

Done when every section is either struck at product level with a reason or walked line by line, and every candidate state is classified:

| Status | Meaning |
|--------|---------|
| Designed | A frame, component, or code path exists and is adequate |
| Inadequate | The product's own state exists but is wrong for this trigger: wrong copy (a validation problem shown as a server error), a recovery that doesn't work, information carried by color or opacity alone |
| Implied | Nothing specific exists; a generic fallback covers it (framework default, browser error, blank area, console error, an unrelated frame that would be reused) |
| Missing | Nothing handles it, including when a matching component variant exists in the library but isn't placed for this trigger |
| Not checked | It may apply, but the source can't show it (behavior in a static file, a backend you couldn't run) |

Missing, Inadequate, and Implied rows are the gaps. Implied belongs there because a generic fallback is where the raw error text and blank panels come from. Record the evidence for each classification and tag how you know it: `[seen]` (observed in the running product or on a frame), `[mocked]` (observed after injecting the failure), `[code]` (read in code, not run), `[inferred]` (reasoned, not observed). Cite file and line, or a Figma node id; names repeat. One row is one trigger with one recovery; split a row when its states recover differently.

A thin, honest inventory is more useful than a padded one. Leave out a candidate that is true of every product of this kind and has nothing specific to this one.

### 4. Prioritize

Rank each gap by consequence, not by how interesting it is:

1. **Dead end, data loss, or unintended cost**: user can't proceed, loses their work, or triggers something costly or irreversible they didn't confirm (failed save with no retry, form wiped on error, expired session mid-checkout, a paid job created without a review step).
2. **Silent failure**: something went wrong and the UI says nothing or says success, to the user or to the operator.
3. **Confusing**: the UI is blank, misleading, or shows internals (empty table with no explanation, "undefined", an error code, a message that blames the wrong cause).
4. **Rough**: works but feels broken (layout jump, truncation without a way to read the rest).

Within a tier, weigh how often it will happen: every page or one page, every user or a segment, normal conditions or unusual ones. A first-run empty state hits every new user, so it outranks a rare 409 conflict. A tier can be empty.

### 5. Define each gap

Read `references/example-definition.md` before writing the first definition.

Done when every gap has a definition: the full template for the three to five highest-ranked gaps, whatever their tier (up to ten for handoff material), and a short form for the rest: Trigger, Copy, Recovery, and Accessibility, one line each. Keep each to what a builder needs, and reuse existing components; "new component needed" is for when none fits. Omit a field that doesn't apply (Layout when nothing visual changes).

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
**Recovery:** the primary action and where it leads, plus a fallback (contact support, go back, copy the text). The user should never be stranded.
**Behavior:** retry/backoff, whether it persists across reload, what is preserved (form values, scroll position, selection), timing (e.g. show the skeleton after 300ms to avoid flash)
**Accessibility:** announcement (`role="alert"` vs `role="status"`), where focus moves, no information carried by color alone
**Open questions:** decisions that belong to product or engineering
```

Copy guidance: say what happened and what to do next, without blame ("We couldn't save your changes. Check your connection and try again." beats "Error 500" and beats "You entered invalid data"). Match the voice found in step 1. The main message is plain language; the reference code sits in secondary text for support.

### 6. Deliver

Produce one document, in this order:

1. **Summary**: scope reviewed and the flow chosen, count of states found by status, and the top gaps by priority (up to five) in one line each.
2. **Inventory table**: `ID | State source | State | Status | Evidence | Priority`. The ID is the `<screen>.<state>` name of the definition, so rows and definitions match; Designed rows get an ID too.
3. **Definitions**: one block per gap, highest priority first.
4. **Not applicable / not checked**: catalog sections struck at product level, other states you ruled out (grouped by catalog section, with the reason), and anything you couldn't verify or sources you couldn't read.
5. **Open questions**: decisions needed from product, design, or engineering, each tied to the state ID it blocks.

Write each definition so it stands alone. It may be pasted into a ticket or handed to a coding agent on its own, so repeat the screen name and component references instead of relying on "see above".

Write the document to the path the user names. If they name none, write it to a markdown file in the working directory when you can write files, and give the summary in your reply; otherwise put the whole document in the reply. If the user hands over a PRD or spec to extend, add the states into it in its own format rather than producing a separate document.

## Judgment calls

- **Prefer fewer, well-defined states over exhaustive lists.** A product with a generic error pattern doesn't need 14 bespoke error screens; it needs the five that differ in what the user should do. Group states that share a recovery path.
- **Match the product's and the material's maturity.** An internal admin tool and a payments flow warrant different depth; so do a WIP exploration and a handoff file.
- **Look for the state between states.** The most-missed ones sit in transitions: the moment after clicking Save, the second a list refreshes with old rows still showing, the instant a permission is revoked while a page is open.
- **Verify before claiming a gap.** A state that exists in a place you didn't look (another page, a hidden layer, a library variant) is a false finding that costs trust.
