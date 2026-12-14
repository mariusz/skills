---
name: ux-dusty-corners
description: Audit designs, PRDs, code or live sites for UX edge cases and “what happens when…” questions. Define missing states and recovery paths for empty, loading, error and interrupted flows.
---

# UX dusty corners

Inspect original materials and linked decisions. Follow the requested scope. If open-ended, choose one flow by product success metric, then prototype start, then frame or navigation order. Ask if still ambiguous. Note maturity, stakes, existing components and voice. Ignore placeholder content in explorations, flag it and inconsistent transitions at handoff.

## Inventory

Use the relevant [source checks](references/sources.md). Walk the happy path and transitions, including prerequisites, side effects, confirmation and operator visibility. Read the full [state catalog](references/state-catalog.md). For each section, either record why it cannot apply or check every item against the flow. Ask what can happen here, what people see and how they recover. Include product-specific risks. Group triggers with identical recovery and split different remedies.

Cite file:line, node ID or reproducible observation. Tag evidence `[seen]`, `[mocked]`, `[code]` or `[inferred]`. Check alternate paths, hidden layers and variants before declaring a gap.

- **Designed** — adequate for this trigger.
- **Inadequate** — specific handling gives misleading information, inaccessible feedback or broken recovery.
- **Implied** — only a generic fallback or unspecified behavior.
- **Missing** — no handling, even if an unused library variant exists.
- **Not checked** — available evidence can't establish the behavior.

Rank Inadequate, Implied and Missing gaps by consequence, then reach within each tier. Use **dead end** for blocked progress, lost work or unconfirmed costly actions, **silent failure** for absent or false feedback, **confusing** for unclear or misleading states and **rough** for usable but awkward ones.

## Deliver the audit

1. Summarize flow, maturity, sources read, counts by status and up to five top gaps.
2. Inventory all states as `ID | State source | State | Status | Evidence | Priority`. Use stable `screen.state` IDs throughout.
3. Define every gap in priority order using the fields below.
4. List every excluded catalog section and group other exclusions by section, with reasons. Identify unread sources and unchecked scope separately.
5. Tie open decisions to state IDs and suggest the next flow with a reason.

Write to the requested path or a Markdown file in the working directory and summarize in chat. If extending a PRD, integrate into its format. If files are unavailable, reply with the document.

## Save a design-agent prompt

After the audit, if it found any Missing, Inadequate or Implied states, automatically save a standalone Markdown prompt beside the audit (or the PRD it extends) as `<audit-stem>.design-agent-prompt.md` (for example `checkout-audit.design-agent-prompt.md`). Use the handoff path the user gives instead. Keep the audit intact and never overwrite unrelated files; add a numeric suffix if the default name is taken. Skip the handoff if the user requests audit-only or there are no gaps. If you cannot write files, or the user requests no writes, put the prompt in a separate copyable block in chat instead; don't claim it was saved. When saving, verify the prompt exists and report both paths.

Write directly to the next agent: design the listed states, not the whole flow. Include the flow and audience, relevant source links or IDs with enough context to work without the audit, and the product voice and component constraints. List every gap in audit priority order using the same `screen.state` IDs, status and priority. For each, give the observed gap and evidence, trigger, expected UI/copy, recovery and accessibility. Carry over relevant behavior and open decisions; label proposals and unknowns. Keep Designed and Not checked out of the task list. Flag engineering-only work as wiring or a dependency, and ask for decisions rather than inventing policy.

Ask for proposed screens or component variants, copy and transitions keyed to the state IDs. Require reuse of existing components where possible, and call out any genuinely new variant or unresolved decision. Do not start design work or send the prompt to another agent.

## Standalone definitions

Read the [worked definitions](references/example-definition.md) before writing the first gap. Repeat the screen and component names in every definition so it can stand alone in a ticket. Match product voice and distinguish proposed thresholds from observed ones.

Use the full template for the top three to five gaps (up to ten at handoff, fewer if fewer exist). For the rest, keep the heading and one line each for Trigger, Copy, Recovery and Accessibility.

```markdown
### <screen>.<state>
**Priority:** <tier>
**Needs:** <design, product decision or engineering>
**Trigger:** <exact condition and thresholds>
**Who sees it:** <affected users>
**Layout:** <component, what stays, changes or becomes disabled>
**Copy:** <headline, explanation without blame, action labels>
**Recovery:** <primary action and destination, fallback>
**Behavior:** <timing, retries, preserved data and reload behavior>
**Accessibility:** <announcement, focus and non-color cues>
**Open questions:** <unresolved decisions>
```
