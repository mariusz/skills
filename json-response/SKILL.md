---
name: json-response
description: Export audit or review findings as validated issues.json for an implementer loop. Use for JSON handoffs when the calling skill has no schema of its own.
---

Preserve any calling skill's schema verbatim. Write to the requested or caller-specified path, defaulting to project-root `issues.json`. Show JSON inline only on request.

## Default format

```json
{
  "source": "Design audit",
  "target": "src/Card.tsx",
  "total": 1,
  "verified": true,
  "coverage_limitations": [],
  "issues": [{
    "id": 1,
    "severity": "medium",
    "category": "padding",
    "location": "src/Card.tsx:12",
    "summary": "Card padding falls short of the spec.",
    "expected": "24px",
    "actual": "20px",
    "fix_instruction": "Set Card padding in src/Card.tsx to 24px.",
    "systemic_group": null
  }],
  "systemic_groups": {}
}
```

- Require all fields except `expected` and `actual`, which belong together for concrete comparisons. Use file:line or a stable selector for location. Make fixes imperative, precise, self-contained and safe to repeat.
- For a confirmed shared cause, consolidate to one issue per affected rule or property. Set `systemic_group` to a slug mapping to `description`, every `affected_locations` entry and a single `fix_instruction` applied once per group. Repeated values alone don't qualify.
- Sort critical → high → medium → low, then number from 1. Set `total` to the issue count. Always emit empty results with 0, `[]` and `{}` for total, issues and groups respectively.
- List unchecked scope as strings. Set `verified` true only for complete coverage with no limitations, regardless of issue count.

Parse the saved file as strict JSON. Check counts, order, IDs, coverage and that referenced slugs exactly match group keys.
