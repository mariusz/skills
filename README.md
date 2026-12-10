# Mariusz's Agent Skills

A personal collection of [agent skills](https://www.npmjs.com/package/skills) — modular instruction sets that teach AI coding assistants (OpenCode, Claude Code, Codex, Cursor, …) how to handle specific tasks the way I want them handled.

Each top-level directory is a single skill, with a `SKILL.md` describing when to trigger it and what to do.

## Installation

Install everything in this repo into all detected agents:

```bash
npx skills add mariusz/skills
```

Install globally (available across all projects):

```bash
npx skills add mariusz/skills -g
```

Install a single skill only:

```bash
npx skills add mariusz/skills --skill mariusz-git-worktrees-setup -g
```

Target a specific agent:

```bash
npx skills add mariusz/skills -a opencode -g
```

Non-interactive (CI / scripts):

```bash
npx skills add mariusz/skills -g -y --all
```

> Requires Node.js. The `skills` CLI auto-detects which agents you have installed and places skills in the correct directory for each one.

## Skills

| Skill | Description |
|-------|-------------|
| [`mariusz-git-worktrees-setup`](./mariusz-git-worktrees-setup/SKILL.md) | Bare-repo + git worktrees workflow for cloning any repository, plus auto-generated `AGENTS.md` documenting the layout. |
| [`pixel-perfect`](./pixel-perfect/SKILL.md) | Audits a rendered page or component against Figma or a supplied design spec, then writes a verified diff table and JSON handoff. |
| [`react-code-smells-review`](./react-code-smells-review/SKILL.md) | Review modern React components for maintainability anti-patterns — force-updates, direct DOM manipulation, props copied into state, misused uncontrolled inputs, render helpers/nested components, prop drilling, inheritance, duplication, bloated props, oversized components/files, and low cohesion. |
| [`json-response`](./json-response/SKILL.md) | Serialize audit/verification findings into a structured JSON blob (`issues.json`) ready for an implementer agent loop. |
| [`excellent-pr`](./excellent-pr/SKILL.md) | Write or update a PR body: ticket, background, user impact, evidence, reviewer-question notes. UI changes get before/after screenshots or video. |
| [`tufte-css`](./tufte-css/SKILL.md) | Build or restyle essays, articles, and docs in Edward Tufte’s typographic style — official tufte.css markup, sidenotes, and tokens, plus how to adopt it in Next.js, Astro, MDX, or Tailwind without restyling app chrome. |
| [`test-suite-audit`](./test-suite-audit/SKILL.md) | Audit a test suite for tests that can't fail, tests pinned to markup or internals, and mocks that disagree with the real API; fix them and prove each rewrite catches the bug. |
| [`ux-dusty-corners`](./ux-dusty-corners/SKILL.md) | Find and define the UX states designers forget — empty, loading, error, partial-failure, offline, permission, first-run, overflow — then spec each gap with trigger, layout, copy, recovery, and accessibility. |

## Adding a new skill

1. Create a new directory at the repo root: `<skill-name>/`
2. Add a `SKILL.md` with frontmatter (`name`, `description`) and the instructions.
3. Commit and push.
4. Users (including future-you on a new machine) get it via `npx skills add mariusz/skills`.

See the [`skills` package docs](https://github.com/vercel-labs/skills) for the SKILL.md format and frontmatter conventions.

## License

Personal use, no warranty. Fork freely.
