---
name: ux-dusty-corners
description: "Find and define UX states missing from a design, PRD, or codebase: empty, loading, error, offline, permission, first-run, overflow, interrupted flows. Use for edge cases, 'what happens when…', or completeness review before build or handoff, even when 'states' is never said."
---

# UX dusty corners

Everything off the happy path gets built anyway, by whoever is coding at 6pm: a blank panel, a raw error string, a spinner that never stops. This skill finds those dusty corners before they ship and defines each one so a designer, an engineer, or a coding agent can build it without guessing.

Two outputs: an **inventory** (what states exist and which are covered) and **definitions** (a short spec for each gap). Ground every claim in evidence from the source; label each assumption as an assumption.

## Workflow

### 1. Fix the scope and gather the source

Identify what is being reviewed: a single screen, a flow, a component, a PRD, or a whole feature. Read the real material instead of working from the user's summary: open the Figma frame or file if a link is given, read the component and its data-fetching code, or read the PRD. Note which states already exist as separate frames, components, or branches. Note the product's voice by reading existing copy, and the design system's existing patterns (empty-state component, toast, inline error, skeleton) so new definitions reuse them.

In Figma, list the variant sets of each component instance on the screen (disabled, focus, error variants may already exist inside); a metadata read shows only instances, so mark variants you couldn't list as *not checked*. Treat placeholder content ("Page title", "Lorem ipsum", grey boxes) as out of scope and say so.

If the scope is large, cover the primary flow thoroughly and list what you skipped. A complete audit of one flow beats a shallow pass over ten.

Done when the scope is named, each source you read is listed, and the existing states, voice, and design-system patterns are noted.

### 2. Find the state sources

States don't come from screens, they come from things that can vary. Walk the happy path and list every one of these:

- **Data the UI displays**: lists, tables, feeds, counts, images, user-generated text. Each can be empty, loading, partial, huge, stale, or malformed.
- **Actions that call something**: submits, saves, deletes, uploads, payments, invites. Each can be slow, fail, fail halfway, run twice, or be abandoned.
- **Inputs**: each can be blank, invalid, too long, pasted, autofilled, or in a script or locale you didn't design for.
- **Dependencies**: network, auth session, permissions and roles, plan limits, feature flags, third-party services, device capabilities.
- **The user's history**: first visit, returning, lapsed, mid-flow, switching devices.

This list is what makes the audit specific to the product. A generic checklist applied without it produces generic findings.

### 3. Sweep the catalog

Read `references/state-catalog.md` in full. For each state source, work through every catalog section and ask: **can this happen, and what does the user see and do when it does?** Done when every state source × catalog section pair is either classified below or struck with a one-line reason. Classify every candidate:

| Status | Meaning |
|--------|---------|
| Designed | A frame, component, or code path exists and is adequate |
| Implied | Handled by a framework default or generic fallback (browser error, blank area, console error) |
| Missing | Nothing handles it |

"Implied" belongs with the gaps. A generic fallback is where the raw error text and blank panels come from. Record the evidence for each classification: the frame name, the file and line, or "no frame found". When you couldn't check, mark it *not checked*. One row is one trigger with one recovery; split a row when its states recover differently.

A thin, honest inventory is more useful than a padded one.

### 4. Prioritize

Rank each gap by consequence, not by how interesting it is:

1. **Dead end or data loss**: user can't proceed or loses their work (failed save with no retry, form wiped on error, expired session mid-checkout).
2. **Silent failure**: something went wrong and the UI says nothing or says success.
3. **Confusing**: the UI is blank, misleading, or shows internals (empty table with no explanation, "undefined", an error code).
4. **Rough**: works but feels broken (layout jump, truncation without a way to read the rest).

Within a tier, weigh how often it will happen. A first-run empty state hits every new user, so it outranks a rare 409 conflict.

### 5. Define each gap

Read `references/example-definition.md` before writing the first definition.

Done when every Missing or Implied state has a definition: the full template for the first two tiers, a one-line trigger and fix for the rest. Keep each to what a builder needs, and reuse existing components; "new component needed" is for when none fits.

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

1. **Summary**: scope reviewed, count of states found by status, and the top five gaps by priority in one line each.
2. **Inventory table**: `State source | State | Status | Evidence | Priority`.
3. **Definitions**: one block per gap, highest priority first.
4. **Not applicable / not checked**: states you ruled out (with the reason) and anything you couldn't verify.
5. **Open questions**: decisions needed from product, design, or engineering, each tied to the state it blocks.

Write each definition so it stands alone. It may be pasted into a ticket or handed to a coding agent on its own, so repeat the screen name and component references instead of relying on "see above".

If the user hands over a PRD or spec to extend, add the states into it in its own format rather than producing a separate document.

## Judgment calls

- **Prefer fewer, well-defined states over exhaustive lists.** A product with a generic error pattern doesn't need 14 bespoke error screens; it needs the five that differ in what the user should do. Group states that share a recovery path.
- **Match the product's maturity.** An internal admin tool and a payments flow warrant different depth.
- **Look for the state between states.** The most-missed ones sit in transitions: the moment after clicking Save, the second a list refreshes with old rows still showing, the instant a permission is revoked while a page is open.
- **Verify before claiming a gap.** A state that exists in a place you didn't look is a false finding that costs trust.
