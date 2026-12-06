# State catalog

Sweep these against the state sources from the workflow. First strike whole sections that can't apply to the product, with a reason. Each line in the rest is a prompt: ask whether it can happen here, and what the user sees if it does. Skip what can't occur.

## 1. Data and content

**Empty**
- First use: the account is new and nothing exists yet. This is a chance to teach and to offer the first action.
- No results: a search or filter matched nothing. Say what was searched; offer to clear filters.
- Cleared: the user finished or deleted everything ("inbox zero", an empty cart). Different tone from first use.
- Empty because of access: data exists but this user can't see it.
- Empty because of a failure: the list is blank because the request failed. Must not look like "no data".
- Zero vs unknown vs not applicable: `0 orders`, `—`, and "not tracked yet" mean different things.

**Quantity extremes**
- Exactly one item (plural/singular copy, layouts that assume a row of three).
- Very many: pagination or virtualization, counts like `1,284,903`, badges that overflow.
- Selection at scale: "select all" across pages, bulk action on thousands.

**Content extremes**
- Very long strings: names, titles, emails, URLs with no spaces. Truncate, wrap, or expand; make sure the full value can be read somewhere.
- Very short or blank: one-character names, whitespace only.
- Missing media: no avatar, no cover image, broken image URL, image still processing.
- Unexpected characters: emoji, RTL scripts, combining marks, HTML or markdown in user text, newlines.
- User or third-party text reused where it wasn't written for: a 1,000-character caption as an image's alt text or a link's accessible name, a title as a page `<title>`.
- Long words in narrow containers; numbers in narrow columns; negative values; very large or very small currency amounts.

**Freshness**
- Stale data shown while a refresh runs; data changed by someone else while open.
- Deleted or archived item still linked from elsewhere.
- Partially loaded: some sections arrived and others failed.
- Duplicates: the same entry twice in a list (history, suggestions, search results); dedupe rule.

## 2. Loading and timing

- Initial load: skeleton vs spinner vs nothing; the flash on fast responses.
- Refresh with data already on screen: keep the old content, signal the update.
- Slow: what appears after 3s, 10s, 30s? Does the user get a way out? Does a request that never answers have a timeout?
- Long-running jobs (export, import, processing): progress, ability to leave and return, completion notification.
- Layout shift when content arrives; reserved space for images and async blocks.
- Pagination and infinite scroll: loading next page, end of list, failure on page 2 while page 1 is fine.
- Time-based: relative times going stale ("just now" after an hour), time zones, DST, dates far in the past or future, expiring items.

## 3. Errors and failures

**Input**
- Validation: inline vs on submit; where focus lands; whether the message says how to fix it.
- Server-side validation that the client couldn't predict (duplicate name, taken email).
- Invalid paste, wrong file type, file too large, unsupported format, corrupt file.

**System**
- Offline or connection dropped mid-session; returning online.
- Timeout; server 5xx; unknown error (the "something went wrong" that still needs a next step).
- Not found: deleted item, bad link, mistyped URL.
- Rate limited or quota exceeded: when can they try again?
- Conflict: someone else edited the same record; version mismatch on save.
- Third-party failure: payment provider, maps, auth provider, embedded content.
- Your own code fails: a code-split chunk 404s because a deploy happened while the tab was open, or a component throws. What is the blast radius: one widget, or the whole page?
- Several statuses collapsed into one message: a validation problem, a rate limit, and an outage all shown as "Something went wrong".
- Partial failure in a batch: 7 of 10 succeeded. Say which failed, and offer to retry only those.
- Payment: card declined, requires authentication, expired card, currency or region unsupported.

**Auth**
- Session expired mid-task: preserve work, return to the same place after sign-in.
- Signed out in another tab; token revoked.

## 4. Interrupted and repeated actions

- Double click or double submit; submit while a previous one is pending.
- Back button, refresh, or closing the tab mid-flow; unsaved changes warning (only when there is something to lose).
- Cancel while in flight: what is rolled back?
- Optimistic update that the server rejects: how does the UI revert and tell the user?
- Undo window for destructive actions vs confirmation dialog; what does confirmation say it will do, specifically?
- Upload interrupted; resume or restart; multiple files with mixed results.
- Deep link into the middle of a flow with missing prerequisites.
- Missing step: the flow never asks for an input the outcome depends on (what to translate, which account to charge).
- Action with side effects: before something is created, sent, charged, or deleted, does the user see what will happen and confirm it? Afterwards, does the confirmation echo what they actually chose?
- Returning later: drafts, saved progress, expired links and tokens.
- Multi-tab and multi-device use.

## 5. Permissions, plans, and account state

- First-run and onboarding: what does a brand-new user see before they have done anything?
- Role-based views: the same screen for viewer, editor, admin. Disabled vs hidden controls, and explaining why something is unavailable.
- Locked by another user; read-only mode; archived or frozen records.
- Plan limits: approaching, at, and over the limit. Trial ending and expired. Downgrade with data over the new limit.
- Feature flags: half-enabled features, links to things the user can't access.
- Account states: unverified email, suspended, pending approval, deleted, SSO-only.
- Required permissions from the device or browser (camera, location, notifications): not yet asked, granted, denied, and "denied permanently".

## 6. Environment and accessibility

- Viewport: small phone, large desktop, landscape, split-screen, browser zoom 200%+.
- Text: larger system text size; localized strings 30–40% longer than English; German compound words; CJK line breaking.
- Locale: date, number, and currency formats; RTL layout mirroring.
- Input modes: keyboard only, touch, screen reader, voice control. Focus order, visible focus, focus after a dialog closes or content is replaced.
- Announcements: whether errors and async results reach assistive tech.
- Preferences: dark mode, high contrast, reduced motion (does any state depend on animation to be understood?).
- Slow devices and slow networks; low storage; blocked cookies or storage; ad blockers breaking third-party scripts.
- JavaScript didn't run or failed: what still works from the server-rendered page? Content hidden until a reveal animation runs, and the animation never fires.
- Print and share views; email or notification renderings of the same data.

## 7. Completion and lifecycle

- Success: what confirms it, and what is the obvious next step? Is it permanent (page) or transient (toast), and can a screen reader user find it?
- Nothing left to do vs nothing yet to do.
- Destructive action completed: undo, recovery, and what happens to dependents.
- Content lifecycle: draft, scheduled, published, expired, archived, deleted, restored.
- Notifications and emails about the above: what if the user clicks after the state changed?
- The operator's side: when a visitor's action fails (a contact message, an order), does the person running the product find out, or is it only logged?
- Account end-of-life: export data, cancel, delete; what remains visible to others.

## 8. AI and generated content

Sweep when the surface sends prompts to a model or shows generated output.

- Pending: time to first token; stream in progress; stop control; what happens to the prompt while waiting.
- Agent actions: the agent creates, sends, buys, or changes something for the user. Is there a review step with a summary of what will happen, a cancel, and a record afterwards?
- Interrupted stream: connection drops mid-answer; partial answer kept or discarded; resume or regenerate.
- Empty or low-confidence answer: nothing found, data too thin, question outside the product's scope.
- Refusal or content filter: the model declines; what the user can change.
- Wrong or stale answer: disclaimer placement, feedback (thumbs, report), regenerate, edit and resend.
- Data scope: what the model can see (this page, this account, all data); how the user knows; what changes when context is removed or unavailable.
- Quota and cost: rate limit, usage cap, plan-gated model; time until reset.
- Follow-up: continuing a thread vs starting fresh; history, clearing it, who else can see it.
- Suggested prompts: loading, none for this context, stale for the current page, repeated across Suggested and Recent.
