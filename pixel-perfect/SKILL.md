---
name: pixel-perfect
description: Compare a rendered page or component with a Figma frame or design spec. Produce a measured visual diff and JSON handoff, and verify requested repairs.
---

# Pixel-perfect verification

## 0. Match the views

Identify scope, design, running URL or HTML fixture, intentional exceptions, and each viewport and state. Match frame size, content and variant. Record relevant zoom, scale or data differences. If blocked, continue where comparable and name exactly what remains unverified.

## 1. Establish expected values

Use the supplied spec directly. For Figma inspect the frame's structured node data and visual preview when available. Inventory each visible element by path and state, recording specified values, units and sources for typography and wrapping, paint and effects, geometry and spacing, assets and crop, and interactions. Compare rendered effects when CSS has no direct equivalent. Screenshots can establish presence or alignment without proving exact CSS values.

## 2. Measure the implementation

Capture the rendered view. Match by role, text and position, verifying each stable selector (prefer `data-testid` or semantic selectors). Read computed styles and bounding boxes for every specified property and instance. Check wrapping, assets and overall composition visually. Retry failed selectors and check variants before reporting a missing child against its existing parent.

Exercise each designed state using real input or DevTools pseudo-state forcing. Synthetic mouse events won't activate CSS hover. Put unreachable states and unavailable measurements in coverage limitations.

## 3. Compare

Normalize colors including alpha and opacity, named weights, equivalent zeros and normal letter spacing. Resolve em/rem and unitless line heights against the appropriate font size. Compare shorthand sides individually. Allow ±1px for geometry and spacing and ±1 per RGB channel unless visibly different. Explain any adjusted tolerance.

Rank by impact, highest first.

- **critical** — missing, obscured or wrong content, broken layout
- **high** — changes the main visual hierarchy, such as a missing container shadow, wrong outer padding or heading size
- **medium** — local styling differences such as secondary text color, control dimensions, corner radius or internal gaps
- **low** — subtle differences such as line height on a single line without clipping or reflow

Consolidate repeated findings only when source inspection confirms the same rule or token. Use one row per affected property with a shared group slug. Equal values alone don't establish a cause.

## 4. Verify

Recheck each row against its spec or node and matched browser element. Remeasure critical and high findings. Exclude intentional exceptions, unspecified properties and equivalent values. Label hypothetical fixes in both outputs.

## 5. Deliver

Always write both files in the requested directory or target project, even with zero findings.

**pixel-perfect-diff.md** — Include date, source, target, viewport and state, exceptions, total and coverage limitations. List only discrepancies in `# | Element | Property | Expected | Actual | Severity | Selector`. Include a Systemic issues section with each confirmed cause, all affected selectors and the fix.

**pixel-perfect-issues.json** — Use URLs or local paths for the source and target.

```json
{
  "source_figma": "design-spec.md",
  "target_url": "target.html",
  "total": 1,
  "verified_match": false,
  "coverage_limitations": [],
  "issues": [{
    "id": 1,
    "severity": "high",
    "element": "Card",
    "property": "padding",
    "expected": "24px",
    "actual": "20px",
    "selector": "[data-testid=\"card\"]",
    "fix_instruction": "Set card padding to 24px.",
    "systemic_group": null
  }],
  "systemic_groups": {}
}
```

Include the state in the element path and use the parent selector for a missing child. Each non-null slug maps to a group with `description`, all `affected_selectors` and one shared `fix_instruction`. Parse the file and reconcile IDs, groups and row count with the report. Set `verified_match` true only for zero issues after full rendered coverage with no limitations. See [examples](EXAMPLES.md) for edge cases.

## Repairs

For audits only, summarize the loop under `### Repair loop` in the report and leave the implementation untouched.

When fixes are requested, check other consumers of shared rules, apply confirmed fixes, reload and remeasure the entire original scope under identical conditions. Refresh both files after each pass. Repeat until verified or stop with remaining differences and the specific blocker if out of scope, unable to measure or making no progress.
