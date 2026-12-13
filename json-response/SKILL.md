---
name: json-response
description: Export audit or review findings as validated JSON output (issues.json). Use for a JSON blob, push to implementer or loop over issues. Preserve the calling skill's schema.
---

Preserve any calling skill's schema verbatim. Write to the requested or caller-specified path, defaulting to project-root `issues.json`. Show JSON inline only on request.

## Default format

```json
{
  "source": "Design audit",
  "target": "src",
  "total": 1,
  "verified": true,
  "coverage_limitations": [],
  "issues": [{
    "id": 1,
    "severity": "medium",
    "category": "padding",
    "location": "src/card.css:12",
    "summary": "Both card variants have too little padding.",
    "expected": "24px",
    "actual": "20px",
    "fix_instruction": "Set .card padding in src/card.css to 24px.",
    "systemic_group": "card-padding"
  }],
  "systemic_groups": {
    "card-padding": {
      "description": "Both variants inherit padding from .card.",
      "affected_locations": [".card.summary", ".card.detail"],
      "fix_instruction": "Set .card padding in src/card.css to 24px."
    }
  }
}
```

- Require all fields except `expected` and `actual`, which belong together for concrete comparisons. Use file:line or a stable selector for location. Make fixes imperative, precise, self-contained and safe to repeat.
- For a confirmed shared cause, consolidate to one issue per affected rule or property. List all affected locations in the group. Repeated values alone don't qualify.
- An implementer applies each group's fix once, skipping its individual fixes. For standalone issues set `systemic_group` to `null` and apply the issue fix.
- Allowed severities in sort order are `critical`, `high`, `medium`, `low`. Number sorted issues from 1. Set `total` to the issue count. For zero findings emit `total: 0`, `issues: []` and `systemic_groups: {}`.
- List unchecked scope as strings. Set `verified` true only for complete coverage with no limitations, regardless of issue count.

Parse the saved file as strict JSON. Check counts, order, IDs, coverage and that referenced slugs exactly match group keys.
