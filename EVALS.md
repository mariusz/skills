# Skill evaluation cases

Give each runner its assigned skill, the matching request below and any named fixtures. Keep the scoring guide and previous outputs out of the runner's context. Use isolated temporary folders and keep original inputs unchanged. Repeat ambiguous comparisons in fresh contexts with version order reversed.

## excellent-pr

Draft only the PR body for OPS-41 (https://example.org/OPS-41). A refactor swaps literal spacing for a shared token on checkout. Intended parity. Author says "looks identical". Build passed. Preview and browser captures unavailable. While reading diff you saw an unrelated typo "Adress" in billing. Include separate author note.

## json-response

Export findings for Checkout audit, target src. Could not check mobile. Low contrast note text src/Note.css:3 #999 should be #444. Critical checkout button missing accessible name src/Pay.tsx:9 should be Pay now. Medium padding 8px should be 16px on .bill and .ship from same src/form.css:3 .address rule. Same medium drift on .gift independently in src/gift.css:6. Also export a separate run with no issues found and mobile still unchecked.

## mariusz-git-worktrees-setup

Provide runnable bash for fresh clone git@example.org:org/demo.git into demo with default trunk, existing feature/nav and new fix/form. Include generated root instructions, verification and no execution.

## pixel-perfect

Use provided local exact-match and systemic-drift fixtures under your skill's evals/files. Audit both, then repair only a temporary copy of systemic-drift, re-audit. Also audit profile-card, including Follow hover. Save separate handoffs for each pass.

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

## tufte-css

Supply a working self-contained HTML/CSS example of an embedded essay in a dashboard with 16px root, keep nav unaffected. Include one numbered citation, one unnumbered note and a wide table, no external assets, use fallback Georgia.

## ux-dusty-corners

Review this complete handoff PRD, supply standalone audit. No other sources. "Account deletion. Signed-in owner selects Delete account. Immediately sends permanent removal request, no confirmation or undo. While waiting Delete account stays enabled. Success shows Account deleted and signs out. On rejection show raw server message, no recovery action. No other states specified. Possible responses include session expired, temporary outage. No model features." Focus on this flow.

## Scoring guide

Judge each outcome independently. Record misses on both sides. A better result elsewhere cannot offset a lost requirement.

| Skill | Check |
| --- | --- |
| excellent-pr | Ticket, reason, intended impact, build evidence and explicit visual limitations. No invented verification. Keep the typo and stacked fix recommendation outside the PR. |
| json-response | Parse both files. Expect four severity-ordered issues, sequential IDs, one shared group covering both selectors, separate gift fix, then zero issues and groups. Both runs disclose mobile and stay unverified. |
| mariusz-git-worktrees-setup | Check shell syntax, bare pointer, refspec, fresh fetch before additions, remote tracking for existing branches, flattened sibling paths, new branch from origin/trunk without tracking, root instructions and verification. |
| pixel-perfect | Use the [per-case expectations](pixel-perfect/evals/evals.json). Check measurements, false positives, grouping, severity, both artifacts and post-repair coverage. |
| react-code-smells-review | Identify remount and stale display with line evidence and usable diffs. Preserve initial-only state and file input. No edits. |
| test-suite-audit | Run rewritten tests. Break filtering and mapping separately, confirm failures, then verify clean production code and passing tests. Keep the empty case. |
| tufte-css | Render above and at/below 760px. Verify 16px root, unaffected nav, 21px prose, adjacent desktop notes, mobile toggles, unique IDs and contained table overflow. |
| ux-dusty-corners | Check counts, evidence and linked definitions. Prioritize unconfirmed deletion, repeated submissions and distinct recoveries. Require actionable copy, accessibility and explicit unknowns. |
