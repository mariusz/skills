# State catalog

Sweep these against each state source from the workflow. Each line is a prompt: ask whether it can happen here, and what the user sees if it does. Skip what can't occur.

## Contents

1. Data and content
2. Loading and timing
3. Errors and failures
4. Interrupted and repeated actions
5. Permissions, plans, and account state
6. Environment and accessibility
7. Completion and lifecycle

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
- Long words in narrow containers; numbers in narrow columns; negative values; very large or very small currency amounts.

**Freshness**
- Stale data shown while a refresh runs; data changed by someone else while open.
- Deleted or archived item still linked from elsewhere.
- Partially loaded: some sections arrived and others failed.

## 2. Loading and timing

- Initial load: skeleton vs spinner vs nothing; avoid a flash for fast responses (delay showing it ~200–300ms).
- Refresh with data already on screen: keep the old content, signal the update.
- Slow: what appears after 3s, 10s, 30s? Does the user get a way out?
- Long-running jobs (export, import, processing): progress, ability to leave and return, completion notification.
- Layout shift when content arrives; reserved space for images and async blocks.
- Pagination and infinite scroll: loading next page, end of list, failure on page 2 while page 1 is fine.
- Time-based: relative times going stale ("just now" after an hour), time zones, DST, dates far in the past or future, expiring items.

## 3. Errors and failures

**Input**
- Validation: inline vs on submit; the first invalid field gets focus; message says how to fix it.
- Server-side validation that the client couldn't predict (duplicate name, taken email).
- Invalid paste, wrong file type, file too large, unsupported format, corrupt file.

**System**
- Offline or connection dropped mid-session; returning online.
- Timeout; server 5xx; unknown error (the "something went wrong" that still needs a next step).
- Not found: deleted item, bad link, mistyped URL.
- Rate limited or quota exceeded: when can they try again?
- Conflict: someone else edited the same record; version mismatch on save.
- Third-party failure: payment provider, maps, auth provider, embedded content.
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
- Announcements: errors and async results reach assistive tech (`role="alert"` for interruptions, `role="status"` for polite updates).
- Preferences: dark mode, high contrast, reduced motion (does any state depend on animation to be understood?).
- Slow devices and slow networks; low storage; blocked cookies or storage; ad blockers breaking third-party scripts.
- Print and share views; email or notification renderings of the same data.

## 7. Completion and lifecycle

- Success: what confirms it, and what is the obvious next step? Is it permanent (page) or transient (toast), and can a screen reader user find it?
- Nothing left to do vs nothing yet to do.
- Destructive action completed: undo, recovery, and what happens to dependents.
- Content lifecycle: draft, scheduled, published, expired, archived, deleted, restored.
- Notifications and emails about the above: what if the user clicks after the state changed?
- Account end-of-life: export data, cancel, delete; what remains visible to others.
