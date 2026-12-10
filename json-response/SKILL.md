---
name: json-response
description: >
  Serialize audit or review findings into a validated JSON handoff file ready for an implementer agent loop.
  Use when the user asks for "JSON output", "JSON blob", "issues.json", "push to implementer", or "loop over issues",
  or when another verification/review skill's findings need handing to an implementer and that skill doesn't already write its own JSON.
---

# JSON Response

Serialize verified findings from an audit or review into a validated JSON file that an implementer agent can process item by item.

## Schema precedence

If the calling skill defines its own JSON shape (for example, `pixel-perfect` defines `source_figma`, `target_url`, `verified_match`, and `coverage_limitations`), follow that calling skill's schema verbatim so its handoff contract stays intact. Use the default schema below for skills that don't define one.

## Output rules

1. **Destination:** write the JSON to the path specified by the user or calling skill; default to `{project-root}/issues.json`. Emit the JSON in chat only if the user explicitly asks for inline JSON output.
2. **Valid JSON:** strict JSON only (no trailing commas, comments, or NaN/undefined).
3. **Ordering:** sort `issues` by severity: `critical` → `high` → `medium` → `low`. Number `id` sequentially starting at `1`.
4. **Zero-findings runs:** still write the file with `"total": 0`, `"issues": []`, and `"systemic_groups": {}`. Set `"verified": true` only when the full requested scope was checked with no `"coverage_limitations"`.
5. **Self-contained fixes:** every `fix_instruction` must be imperative (start with a verb like `Set`, `Replace`, `Update`, `Remove`), name the exact target and value/change, and be safe to apply idempotently without external context.

## Default schema

```json
{
  "source": "<spec, standard, or audit name>",
  "target": "<audited repo, URL, or path>",
  "total": 1,
  "verified": true,
  "coverage_limitations": [],
  "issues": [
    {
      "id": 1,
      "severity": "critical | high | medium | low",
      "category": "<rule, property, or smell name>",
      "location": "<file:line or stable CSS selector>",
      "summary": "<one-sentence description of the issue>",
      "expected": "<optional: expected value or behavior>",
      "actual": "<optional: observed value or behavior>",
      "fix_instruction": "<complete, imperative, idempotent fix>",
      "systemic_group": "<slug | null>"
    }
  ],
  "systemic_groups": {
    "<slug>": {
      "description": "<shared root cause>",
      "affected_locations": ["<loc1>", "<loc2>"],
      "fix_instruction": "<single root-cause fix>"
    }
  }
}
```

### Field rules

| Field | Required | Notes |
|---|---|---|
| `total` | yes | Must equal `issues.length` |
| `verified` | yes | `true` only when the full scope was checked (`coverage_limitations` is empty) |
| `coverage_limitations` | yes | Array of strings naming unchecked scope; `[]` when complete |
| `id` | yes | Sequential 1-based integer |
| `severity` | yes | One of `critical`, `high`, `medium`, `low` |
| `category` | yes | Short label for the rule, smell, or CSS property |
| `location` | yes | `file:line` reference or stable CSS selector (never hashed/generated classes) |
| `summary` | yes | Concise human-readable description |
| `expected` / `actual` | optional | Include when the finding is a concrete value comparison; omit otherwise |
| `fix_instruction` | yes | Actionable without reading the full report |
| `systemic_group` | yes | `null` if standalone; matching key in `systemic_groups` if systemic |

## Systemic groups

Group issues only after confirming they share a root cause (such as a shared CSS token, helper, or config); a repeated value alone doesn't prove it.

- Consolidate the pattern into **one** row in `issues[]` referencing the `systemic_group` slug (or one row per affected property/rule sharing that slug), rather than duplicating identical findings.
- List every affected target under `systemic_groups[slug].affected_locations` and put the single root-cause fix in `systemic_groups[slug].fix_instruction`.

## Implementer loop contract

An implementer agent consumes the file as:

```
applied_groups = set()
for issue in issues:
  if issue.systemic_group:
    if issue.systemic_group not in applied_groups:
      apply systemic_groups[issue.systemic_group].fix_instruction
      applied_groups.add(issue.systemic_group)
  else:
    apply issue.fix_instruction at issue.location
```

## Done when

- The JSON file parses cleanly (verify with `jq . <file>` or `python3 -m json.tool <file>`).
- `total` equals `issues.length`, `id`s are sequential `1..N`, and `issues` is sorted `critical` → `low`.
- Every non-null `systemic_group` key resolves in `systemic_groups`, and every `systemic_groups` entry is referenced by at least one issue.
- `verified` is `false` whenever `coverage_limitations` is non-empty.
