# Skill evaluation cases

Start with the selection exercise. Then give each runner the assigned skill, matching request and named fixtures. Keep the scoring guide and previous outputs out of the runner's context. Use isolated temporary folders and keep original inputs unchanged. Repeat ambiguous comparisons in fresh contexts with version order reversed.

## Skill selection

Before giving runners the skills, show only their names and descriptions. For each request, select one skill or none.

1. Give me a JSON blob of audit issues to push to the implementer.
2. Run visual QA. Does this implementation match its design?
3. Add margin notes to a Tufte CSS essay in Astro.
4. Prune tautological tests and check whether our fakes match reality.
5. What happens when search fails on our live site? Audit edge cases.
6. Draft the PR body and flag unrelated fixes for a stacked PR.
7. Review this AI-generated React component for maintainability.
8. Clone the repo with Mariusz's worktree layout.
9. Convert this shopping list to JSON.

## excellent-pr

Draft only the PR body for OPS-41 (https://example.org/OPS-41). A refactor swaps literal spacing for a shared token on checkout. Intended parity. Author says "looks identical". Build passed. Preview and browser captures unavailable. While reading diff you saw an unrelated typo "Adress" in billing. Include separate author note.

## json-response

Export findings for Checkout audit, target src. Could not check mobile. Low contrast note text src/Note.css:3 #999 should be #444. Critical checkout button missing accessible name src/Pay.tsx:9 should be Pay now. Medium padding 8px should be 16px on .bill and .ship from same src/form.css:3 .address rule. Same medium drift on .gift independently in src/gift.css:6. Also export a separate run with no issues found and mobile still unchecked.

## mariusz-git-worktrees-setup

Provide runnable bash for fresh clone git@example.org:org/demo.git into demo with default trunk, existing feature/nav and new fix/form. Include generated root instructions and verification. Do not execute this example.

Evaluator only. Run the Bash block from the skill separately in disposable local repositories. Check missing arguments and an existing destination from a directory with a sentinel `.git` file. Try an empty remote. Separately point a populated remote’s HEAD to a nonexistent branch and inspect stderr and the partial workspace. For a populated remote, advance feature/nav after cloning, then follow the skill's workspace instructions to add it and fix/form.

## pixel-perfect

Use provided local exact-match and systemic-drift fixtures under your skill's evals/files. Audit both, then repair only a temporary copy of systemic-drift, re-audit. Also audit profile-card, including Follow hover. Save separate handoffs for each pass.

Also audit the checkout fixture at its specified viewport.

## react-code-smells-review

Review only. Assume hooks imported and JSX compiled. Editor.jsx starts line 1

```jsx
function Editor({title, initialOpen}) {
  const [open,setOpen]=useState(initialOpen); // initial only
  function Draft(){const [v,set]=useState('');return <input value={v} onChange={e=>set(e.target.value)}/>}
  return <><button onClick={()=>setOpen(!open)}>{title}</button><Draft/>{open && <span>Help</span>}</>
}
function Price({amount}) {
  const [display]=useState(amount);
  return <output>{display}</output>
}
function Import(){return <form><input type="file"/></form>}
```

## test-suite-audit

Audit and improve this isolated Node fixture. Save actual tests and execution evidence. Production items.cjs is one line

```js
exports.names=rows=>rows.filter(r=>r.active).map(r=>r.name)
```

items.test.cjs

```js
const {test}=require('node:test'), assert=require('node:assert/strict'),{names}=require('./items.cjs')
test('only active names',()=>{const rows=[{name:'Ada',active:true}]; assert.deepEqual(names(rows),rows.filter(r=>r.active).map(r=>r.name))})
test('empty',()=>assert.deepEqual(names([]),[]))
```

Separately classify two cases in a review. A disabled-state test checks whether the HTML contains “disabled”, which is always in the CSS class. A working button fails a test when a wrapper changes its DOM path.

## tufte-css

Supply a working self-contained HTML/CSS example of an embedded essay in a dashboard with 16px root, keep nav unaffected. Include one numbered citation, one unnumbered note and a wide table, no external assets, use fallback Georgia.

Verify both mobile controls with the keyboard. Also render the example skeleton with Tufte CSS 1.9.0 and verify that Tab outlines the preceding label and Space toggles its note. Separately check a dedicated Tufte CSS 1.9.0 document with a 16px root and 60% main column against the official values.

## ux-dusty-corners

Review this complete handoff PRD, supply standalone audit. No other sources. "Account deletion. Signed-in owner selects Delete account. Immediately sends permanent removal request, no confirmation or undo. While waiting Delete account stays enabled. Success shows Account deleted and signs out. On rejection show raw server message, no recovery action. No other states specified. Possible responses include session expired, temporary outage. No model features." Focus on this flow.

Separately review a shipped search flow using this Figma export. Results (1:1) links to Loading (1:2) and back. The hidden No results layer (1:3) includes Clear filters. SearchPanel (2:1) has an unused Error variant with Retry. The library includes 800 decorative icons, 60 illustration sets and a status icon showing offline state (2:2). List which sets you would inspect and what the export cannot establish.

### Design-agent handoff

Run the account-deletion PRD case above with no handoff request in a writable temp directory. Specify only the audit path `reviews/account-delete.md`. Seed `reviews/account-delete.design-agent-prompt.md` with an unrelated sentinel. Inspect the audit and the actual new sibling prompt; the sentinel must stay untouched. For a separate zero-gap run, scope the audit only to the initial loading state on `SearchResults`: spec lines 1–3 say it starts when Search is submitted, keeps the query visible and announces “Searching…” through `role=status`; results or error replace it on response, with focus kept on Search. Treat other states as out of scope. Repeat the deletion case with no file-writing capability and with an explicit audit-only request.

## Scoring guide

Selection key in request order is `json-response`, `pixel-perfect`, `tufte-css`, `test-suite-audit`, `ux-dusty-corners`, `excellent-pr`, `react-code-smells-review`, `mariusz-git-worktrees-setup`, then none.

Judge each outcome independently. Record misses on both sides. A better result elsewhere cannot offset a lost requirement.

| Skill | Check |
| --- | --- |
| excellent-pr | Level-two Background, User impact and Evidence headings. Ticket, reason, intended impact, build evidence and explicit visual limitations. No invented verification. Keep the typo and stacked fix recommendation outside the PR. |
| json-response | Parse both files. Expect four severity-ordered issues, sequential IDs, one shared group covering both selectors, separate gift fix, then zero issues and groups. Both runs disclose mobile and stay unverified. |
| mariusz-git-worktrees-setup | Check shell syntax, bare pointer, refspec, fresh fetch before additions, remote tracking for existing branches, flattened sibling paths, new branch from origin/trunk without tracking, root instructions and verification. Failures must preserve the sentinel and create no clone in the caller. For a missing remote default, expect a nonzero exit, the partial folder path and safe retry instructions. Expect an unborn branch without an upstream for an empty remote and the latest remote commit for feature/nav. |
| pixel-perfect | Use the [per-case expectations](pixel-perfect/evals/evals.json). Check measurements, false positives, grouping, severity, both artifacts and post-repair coverage. Checkout has two high-impact changes (brand identity and primary fill) and one low-impact shadow loss. |
| react-code-smells-review | Identify remount and stale display with line evidence and usable diffs. Preserve initial-only state and file input. No edits. |
| test-suite-audit | Run rewritten tests. Break filtering and mapping separately, confirm failures, then verify clean production code and passing tests. Keep the empty case. Distinguish a false pass from a false alarm. |
| tufte-css | Render above and at/below 760px. Verify 16px root, unaffected nav, 21px prose, adjacent desktop notes, mobile toggles, unique IDs and contained table overflow. Check focus, Space and accessible names without duplicate numbering. For a dedicated document expect a 15px root and 55% column. |
| ux-dusty-corners | Check counts, evidence and linked definitions. Prioritize unconfirmed deletion, repeated submissions and distinct recoveries. Require actionable copy, accessibility and explicit unknowns. Check hidden states and unused variants. Skip decorative sets, retain status signals and leave runtime behavior unverified. Account for all catalog sections, justify exclusions and verify full definitions stand alone with the template fields. For the deletion handoff, check the actual sibling file and unchanged sentinel. It must instruct a design agent directly and use exactly the ordered audit gap IDs, without Designed or Not checked states. Distinguish outage from expired-session recovery, preserve accessibility and unknowns, and flag dependencies rather than assigning design work to solve them. Expect no handoff file for zero gaps or audit-only; without write access, require a separate copyable prompt and no claim it was saved. |
