# Example: filled-in definitions

Illustrative. This shows the level of detail and tone to aim for. It is not a template for a specific product; take real component names and copy voice from the product under review.

## Inventory excerpt (invoice list screen)

| ID | State source | State | Status | Evidence | Priority |
|---|---|---|---|---|---|
| invoices.empty-first-use | Invoice list | Empty, first use | Missing | `[code]` No frame; `InvoiceTable.tsx:41` renders headers with no rows | confusing |
| invoices.empty-filtered | Invoice list | Empty, filters matched nothing | Implied | `[seen]` Same blank table; filter chips remain, no message | confusing |
| invoices.load-failed | Invoice list | Load failed | Implied | `[mocked]` 503 on `/api/invoices`: `useInvoices` only logs the error; table stays on skeleton | dead end |
| invoices.send-failed | "Send invoice" action | Fails after click | Inadequate | `[mocked]` 422 (missing customer email) shows "Server error, try later" | confusing |
| invoices.send-double | "Send invoice" action | Double click | Missing | `[code]` No pending state on `SendButton` | rough |
| invoices.long-name | Customer name column | Very long name | Designed | `[seen]` Frame "Row / long name" (12:480) truncates with tooltip | n/a |
| session.expired | Session | Expired mid-edit | Missing | `[code]` 401 redirects to /login, draft lost | dead end |

Not applicable: §8 *AI and generated content* (the product has no model features). Considered, not applicable: *Offline* (the app requires a connection and already shows the global offline banner), *Single item* (the table layout is the same for 1 or many rows).

## Definition 1

### invoices.load-failed

**Priority:** dead end
**Needs:** engineering only (existing `EmptyState` error variant)
**Trigger:** the invoices request returns 5xx or times out after 10s. (A 401 is handled by `session.expired`; a 403 by `invoices.no-access`.)
**Who sees it:** all users
**Layout:** replace the table body with the existing `EmptyState` component (variant `error`). Keep the page header, filters, and "New invoice" button usable; if filter state was set, preserve it.
**Copy:**
- Headline: We couldn't load your invoices
- Body: Something went wrong on our side. Your invoices are safe. Try again in a moment.
- Action: Try again (primary). Secondary text link: Contact support
**Recovery:** "Try again" re-requests and shows the loading skeleton; on repeated failure the third attempt swaps the body for "Still not working? Reference code `{requestId}`" with a copy button. "Contact support" opens the existing support form pre-filled with the code.
**Behavior:** no automatic retry loop; one automatic retry after 2s before first showing the error (transient failures are common). The error clears when a request succeeds. Not persisted across reload.
**Accessibility:** the container uses `role="alert"` so it is announced when it replaces the skeleton. Focus stays where it was unless the user triggered the load, in which case move focus to the headline.
**Open questions:** does the API return a request ID on 5xx? (Engineering.)

## Definition 2

### invoices.empty-first-use

**Priority:** confusing (every new account sees this)
**Needs:** product decision (do drafts count?), then design
**Trigger:** request succeeds, zero invoices exist for the account, and no filters are applied.
**Who sees it:** users with permission to create invoices. Viewers see the same layout without the action, with the body "No invoices yet."
**Layout:** `EmptyState` component (variant `first-use`) in place of the table; hide the filter bar, since there is nothing to filter.
**Copy:**
- Headline: Send your first invoice
- Body: Invoices you create show up here, with their payment status.
- Action: New invoice (primary)
**Recovery:** action opens the same flow as the header "New invoice" button; there should be only one "New invoice" button visible, so hide the header one in this state.
**Behavior:** disappears as soon as the first invoice, including a draft, exists.
**Accessibility:** standard heading level for the page section; no live announcement, since this is the initial content and not a change.
**Open questions:** should drafts count as "existing" for this state? (Product.)

## Short form (lower-ranked gaps)

### invoices.send-double

**Priority:** rough
**Trigger:** the user clicks "Send invoice" again before the first request returns.
**Copy:** button label changes to "Sending…" while pending.
**Recovery:** the button is disabled while pending; a second click does nothing.
**Accessibility:** set `aria-disabled` and keep focus on the button; announce the result through the existing toast's `role="status"`.
