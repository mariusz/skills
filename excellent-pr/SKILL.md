---
name: excellent-pr
description: "Write or update a PR body for any change: ticket, background, user impact, evidence, reviewer-question notes. UI changes get before/after screenshots or video. Defects spotted on a touched surface go into a stacked PR."
---

# Excellent PR

Excellence principles, applied to every change:

- Scope small enough to do it well.
- Push back when clarity, craft, performance, or trust is at risk. Say so in chat with a concrete reason and an alternative.
- Leave every surface better than you found it.
- Be empirical. Look at the change running before calling it done, and show what you saw.

A PR body is short because a long one is a _slop grenade_: the reviewer loses the change inside the description.

## Body

```markdown
[PROJ-123](<ticket url>)

## Background

<why this change exists, one to three sentences>

## User impact

<what gets better for the user, e.g. long messages are easier to read>

## Evidence

<how the change was verified, e.g. tested in Chromium>

<screenshots, video, or test output>

## Implementation notes

- <only what makes a reviewer ask a question>
```

- Omit the ticket line when no ticket exists.
- Implementation notes hold the unconventional hack, the workaround for a limitation, the surprising choice. Omit the section when nothing qualifies.
- Evidence for a UI or style change is before and after captured in a real browser, both shown, motion as video. If the project documents how to run and capture the app, read that first. For non-UI changes it is the failing and passing test run (or command output proving the behavior).
- Check visually yourself before writing the body using an available browser tool (built-in browser, Playwright, or browser extension). Run the app, walk the touched surfaces and their states (hover, focus, empty, mobile width), and capture "before" from the base branch (via a separate worktree, clean checkout, or deployed preview so you never clobber local work) and "after" from the change. Lint, build, and diff checks can pass while the page looks wrong.
- Keep binary screenshots/videos out of git commits. Embed hosted URLs when an upload mechanism is available; if updating the PR via CLI without image-upload support, verify the captures visually yourself, leave clearly marked upload slots in Evidence (never broken local file paths), and hand the local file paths to the user in chat to drop into the PR.
- Refactors, token swaps, and other changes meant to look the same still get before and after shots. Matching screenshots are the evidence, and any visible difference goes in the body.
- If no browser can be used, say so under Evidence and list what was not checked. Never imply a visual check that did not happen.
- Follow the repository's own PR conventions for title, ticket references, and attribution.
- Run a humanizing pass over the prose so it reads like a person wrote it.

Done when the reviewer grasps what changed and why in under a minute, each sentence of User impact is visible in the evidence (after looking at every image yourself and confirming "before" shows the old code), and every implementation note answers a question they would otherwise ask.

## Defects found on the way

Keep unrelated defects out of the original PR and its body:

- When fixing defects is in scope (or approved by the author), fix them in a stacked PR: base is the current PR's branch, same ticket unless told otherwise, its own evidence, its own short body. Tell the author in chat.
- When you were only asked to write or update the current PR body, do not silently push extra branches — report the defect in chat with a concrete recommendation to fix it in a stacked PR.

Done when the original PR body stays focused on its own change and every spotted defect is either opened as a stacked PR or surfaced to the author in chat.
