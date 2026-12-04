---
name: ux-dusty-corners
description: "Find and define the UX states designers forget: empty, loading, error, partial-failure, offline, permission, first-run, overflow, and interrupted-flow states. Audits a screen, flow, Figma frame, PRD, or codebase for missing states, then writes a spec for each gap (trigger, layout, copy, recovery, accessibility). Use whenever someone asks about edge cases, empty states, error handling, 'what happens when…', or wants a design, PRD, or UI reviewed for completeness before build or handoff, even if they never say 'states'."
---

# UX edge states

A happy-path design answers "what does this look like when everything works and there is plenty of data?" Users spend a surprising share of their time elsewhere: on a first visit with nothing in the account, on a flaky train connection, one permission short of the thing they need, three seconds into a request that never returns. Those moments get built anyway, by whoever is coding at 6pm, and the result is a blank panel, a raw error string, or a spinner that never stops.

This skill finds those moments before they ship and defines each one well enough that a designer, an engineer, or a coding agent can build it without guessing.

Two outputs: an **inventory** (what states exist and which are covered) and **definitions** (a short spec for each gap). Don't invent product facts. When something is an assumption, label it as one.

## Workflow

### 1. Fix the scope and gather the source

Identify what is being reviewed: a single screen, a flow, a component, a PRD, or a whole feature. Read the real material instead of working from the user's summary: open the Figma frame or file if a link is given, read the component and its data-fetching code, or read the PRD. Note which states already exist as separate frames, components, or branches. Note the product's voice by reading existing copy, and the design system's existing patterns (empty-state component, toast, inline error, skeleton) so new definitions reuse them.

If the scope is large, cover the primary flow thoroughly and list what you skipped. A complete audit of one flow beats a shallow pass over ten.

### 2. Find the state sources

States don't come from screens, they come from things that can vary. Walk the happy path and list every one of these:

- **Data the UI displays**: lists, tables, feeds, counts, images, user-generated text. Each can be empty, loading, partial, huge, stale, or malformed.
- **Actions that call something**: submits, saves, deletes, uploads, payments, invites. Each can be slow, fail, fail halfway, run twice, or be abandoned.
- **Inputs**: each can be blank, invalid, too long, pasted, autofilled, or in a script or locale you didn't design for.
- **Dependencies**: network, auth session, permissions and roles, plan limits, feature flags, third-party services, device capabilities.
- **The user's history**: first visit, returning, lapsed, mid-flow, switching devices.

This list is what makes the audit specific to the product. A generic checklist applied without it produces generic findings.

### 3. Sweep the catalog

For each state source, work through the relevant categories in `references/state-catalog.md` and ask: **can this happen, and what does the user see and do when it does?** Classify every candidate:

| Status | Meaning |
|--------|---------|
| Designed | A frame, component, or code path exists and is adequate |
| Implied | Handled by a framework default or generic fallback (browser error, blank area, console error) |
| Missing | Nothing handles it |

"Implied" belongs with the gaps. A generic fallback is where the raw error text and blank panels come from. Record the evidence for each classification: the frame name, the file and line, or "no frame found". If you couldn't check, say so, and don't mark it Designed by default.

Drop states that can't occur and say why in one line. A thin, honest inventory is more useful than a padded one.

### 4. Prioritize

Rank each gap by consequence, not by how interesting it is:

1. **Dead end or data loss**: user can't proceed or loses their work (failed save with no retry, form wiped on error, expired session mid-checkout).
2. **Silent failure**: something went wrong and the UI says nothing or says success.
3. **Confusing**: the UI is blank, misleading, or shows internals (empty table with no explanation, "undefined", an error code).
4. **Rough**: works but feels broken (layout jump, truncation without a way to read the rest).

Within a tier, weigh how often it will happen. A first-run empty state hits every new user, so it outranks a rare 409 conflict.

### 5. Define each gap

Write a definition for every Missing or Implied state in the first two tiers, and for the rest as time allows. Use the template below. Keep each to what a builder needs, and reuse existing components wherever possible; say "new component needed" only when none fits. A filled-in example is in `references/example-definition.md`.

```markdown
### <screen>.<state>  (e.g. invoices.empty-first-run)

**Priority:** dead end | silent failure | confusing | rough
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

Copy guidance: say what happened and what to do next, without blame ("We couldn't save your changes. Check your connection and try again." beats "Error 500" and beats "You entered invalid data"). Match the voice found in step 1. Never expose internal error strings, IDs, or stack traces as the main message; keep a reference code available as secondary text for support.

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
- **Match the product's maturity.** An internal admin tool and a payments flow warrant different depth. Say what you assumed.
- **Look for the state between states.** The most-missed ones sit in transitions: the moment after clicking Save, the second a list refreshes with old rows still showing, the instant a permission is revoked while a page is open.
- **Verify before claiming a gap.** Check the code and the design file. A state that exists in a place you didn't look is a false finding that costs trust.
- **Design and engineering gaps differ.** Mark each definition as needing design work, needing a product decision, or needing only engineering to wire up an existing pattern. This tells the reader who has to act.
