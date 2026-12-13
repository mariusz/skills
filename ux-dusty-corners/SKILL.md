---
name: ux-dusty-corners
description: Find and specify missing UX states and recovery paths in designs, PRDs, code or live flows before handoff.
---

# UX dusty corners

Inspect original materials and linked decisions. Follow the requested scope. If open-ended, choose one flow by product success metric, then prototype start, then frame or navigation order. Ask if still ambiguous. Note maturity, stakes, existing components and voice. Ignore placeholder content in explorations, flag it and inconsistent transitions at handoff.

## Inventory

Use the relevant [source checks](references/sources.md). Walk the happy path and transitions, including prerequisites, side effects, confirmation and operator visibility. Apply each relevant section of the [state catalog](references/state-catalog.md) to data, actions, inputs, dependencies and user history. Ask what can happen here, what people see and how they recover. Include product-specific risks. Group triggers with identical recovery and split different remedies.

Cite file:line, node ID or reproducible observation. Tag evidence `[seen]`, `[mocked]`, `[code]` or `[inferred]`. Check alternate paths, hidden layers and variants before declaring a gap.

- **Designed** — adequate for this trigger.
- **Inadequate** — specific handling gives misleading information, inaccessible feedback or broken recovery.
- **Implied** — only a generic fallback or unspecified behavior.
- **Missing** — no handling, even if an unused library variant exists.
- **Not checked** — available evidence can't establish the behavior.

Rank Inadequate, Implied and Missing gaps by consequence, then reach within each tier. Use **dead end** for blocked progress, lost work or unconfirmed costly actions, **silent failure** for absent or false feedback, **confusing** for unclear or misleading states and **rough** for usable but awkward ones.

## Deliver one document

1. Summarize flow, maturity, sources read, counts by status and up to five top gaps.
2. Inventory all states as `ID | State source | State | Status | Evidence | Priority`. Use stable `screen.state` IDs throughout.
3. Define every gap in priority order using the fields below.
4. Group exclusions by catalog section with reasons. Identify unread sources and unchecked scope separately.
5. Tie open decisions to state IDs and suggest the next flow with a reason.

Write to the requested path or a Markdown file in the working directory and summarize in chat. If extending a PRD, integrate into its format. If files are unavailable, reply with the document.

## Standalone definitions

For every gap give the ID, exact **trigger**, ready-to-use **copy**, **recovery** with primary action and fallback, and **accessibility** including announcements, focus and non-color cues. Match product voice, explain what happened without blame and offer a next step. Keep support codes secondary.

Expand the top three to five gaps (up to ten at handoff, fewer if fewer exist). Include priority, work needed (design, product decision or engineering), affected users, layout and existing components, headline/body/action labels, timing, retries, preserved state, persistence and open questions as applicable. Distinguish proposed thresholds from observed ones. See [worked definitions](references/example-definition.md) if needed.
