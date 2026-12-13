---
name: excellent-pr
description: Write or update a pull request description with user impact, verification evidence and before/after captures for UI changes.
---

Follow repository conventions for title, ticket links and attribution. Write for a reviewer with a minute to spare. Support each impact claim with evidence. Give the draft a final pass for natural, plain language.

- Link the ticket first if one exists.
- **Background** — why the change was needed in one to three sentences.
- **User impact** — what changes for the user.
- **Evidence** — how you verified it and what you observed.
- **Implementation notes** — include only surprising decisions or workarounds a reviewer would question. Otherwise omit.

For nonvisual changes show failing and passing tests or command output demonstrating the behavior.

For UI changes follow project capture instructions. Compare the base in a separate checkout or preview with the change in a real browser. Inspect relevant states including hover, focus, empty and mobile. Show both versions even for intended visual parity, use video for motion, and call out unexpected differences. Inspect every capture and confirm the baseline shows the old code.

Keep media out of Git. Embed hosted URLs when available. Otherwise leave labeled upload slots and share local paths in chat. Disclose missing checks under Evidence.

Keep unrelated defects out of this PR. In chat, recommend a specific fix in a stacked PR based on the current branch. Only open it when authorized, with its own description and evidence and the same ticket unless directed otherwise.
