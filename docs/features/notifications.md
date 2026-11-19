# Notifications (Admin Console)

## Overview

The Notifications feature is a bell icon in the top bar of the super-admin console. It shows the super-admin a short list of things that need attention across all tenant companies: invoices that are overdue and unpaid, companies suspended for non-payment, and subscriptions that will end within the next 7 days.

The bell is read-only. There is no "mark as read" or history. Every 60 seconds it re-fetches the current list from the backend and shows the count as a red badge. Clicking any item takes the admin to that company's detail page so they can act on it.

## Screens & routes

The bell is not a page of its own. It is a component rendered inside the dashboard layout, so it appears on every authenticated admin route.

- Mounted in `src/app/(dashboard)/layout.tsx` (line 162), inside the top bar.
- Visible on all routes under the `(dashboard)` route group (e.g. `/`, `/companies`, `/billing`).
- Clicking a notification item calls `router.push('/companies/${tenant_id}')` — it navigates to the company detail page for that tenant.

The UI itself is an Ant Design `Dropdown` opened by clicking the `BellOutlined` icon. The dropdown shows a header with a count tag, then one row per alert (severity icon + company name + message), or an `Empty` state when there is nothing.

## Key files

| File | Responsibility |
|------|----------------|
| `src/components/NotificationBell.tsx` | The bell component: polling, badge count, dropdown list, click-to-navigate. |
| `src/lib/endpoints.ts` | `ADMIN_ENDPOINTS.NOTIFICATIONS = "/admin/notifications"`. |
| `src/lib/api.ts` | Axios client (`baseURL` `/api/v1`), attaches Bearer token, auto-refreshes on 401. |
| `src/lib/types.ts` | `AdminNotification`, `NotificationsResponse`, `ApiResponse<T>` types. |
| `src/i18n/en.ts` / `src/i18n/lo.ts` | `notifications` strings (`title`, `empty`). |
| `src/theme/themeConfig.ts` | Theme tokens (primary indigo `#6366F1`); severity colors come from Ant tokens. |
| `internal/platform/admin/notifications.go` (backend) | Builds the alert list, defines types/severities, registers `GET /admin/notifications`. |

## Data flow

```
Bell mounts / every 60s (REFRESH_MS)
        │
        ▼
api.get(ADMIN_ENDPOINTS.NOTIFICATIONS)          [src/lib/api.ts + endpoints.ts]
        │   GET /api/v1/admin/notifications  (Bearer token)
        ▼
Handler.AdminNotifications                       [notifications.go]
        │
        ▼
Service.AdminNotifications  ──► Repository:       (control DB queries)
        │   • OverdueInvoiceNotifications  (invoices JOIN tenants)
        │   • SuspendedTenants             (tenants)
        │   • ExpiringSubscriptions        (subscriptions JOIN tenants)
        ▼
{ success, data: { count, items[] }, error, meta }
        │
        ▼
setItems(data.data.items)  ──► badge count + dropdown rows
```

The bell polls on a timer (60s, `REFRESH_MS` in `NotificationBell.tsx`). Each poll is one GET. The backend runs three separate control-DB queries, concatenates the results into one `items` array with a `count`, and returns them in the standard response envelope. The frontend reads only `data.data.items` (it ignores `count` and uses `items.length` for the badge). Errors are swallowed silently (`catch { /* non-critical */ }`), so a failed poll just leaves the last list in place.

## API contract

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/v1/admin/notifications` | Return current admin alerts (overdue invoices, suspended tenants, expiring subscriptions). |

Response envelope is the standard `{ success, data, error, meta }`. Here `data` is:

```json
{
  "count": 2,
  "items": [
    {
      "type": "past_due_invoice",
      "severity": "error",
      "tenant_id": "…",
      "tenant_name": "Acme Co",
      "invoice_id": "…",
      "invoice_number": "INV-001",
      "amount": 1500000,
      "currency": "LAK",
      "date": "2026-09-01T00:00:00Z",
      "message": "Invoice INV-001 for Acme Co is overdue (…)"
    }
  ]
}
```

`type` is one of `past_due_invoice`, `tenant_suspended`, `subscription_soon`. `severity` is `error` or `warning`. `invoice_*`, `amount`, `currency`, `date` are optional (omitted when not relevant — e.g. suspended-tenant alerts have no invoice). No pagination — the whole list is returned at once.

### What events produce notifications (backend logic)

Defined in `internal/platform/admin/notifications.go`, `Service.AdminNotifications`:

1. `past_due_invoice` (severity `error`) — invoices where `status = 'past_due'` OR (`status = 'open'` AND `due_date < now`). Query: `OverdueInvoiceNotifications`.
2. `tenant_suspended` (severity `error`) — tenants with `status = 'suspended'` and not deleted. Query: `SuspendedTenants`.
3. `subscription_soon` (severity `warning`) — active subscriptions whose `current_period_end` falls between now and now + 7 days (`expiringWindow`). Query: `ExpiringSubscriptions`.

These are computed live on each request. There is no notifications table and nothing is stored or marked read.

## i18n

Strings live under the top-level `notifications` key in both `src/i18n/en.ts` (line 283) and `src/i18n/lo.ts` (line 281). Only two keys exist: `title` and `empty`.

To change or add a label, edit **both** files (keep the same key shape) and read it in the component via `useI18n()` → `t.notifications.<key>`. Example, adding a "View all" label:

- `en.ts`: `notifications: { title: "Notifications", empty: "No notifications", viewAll: "View all" }`
- `lo.ts`: same keys with Lao text.
- Component: `{t.notifications.viewAll}`.

Note: the alert `message` text itself is built in Go (`fmt.Sprintf` in `notifications.go`) and is **English-only** — it is not translated on the frontend.

## Customize it

All edits below are in `src/components/NotificationBell.tsx` unless stated.

**Change a label (i18n).** Edit `notifications.title` / `notifications.empty` in both `src/i18n/en.ts` and `src/i18n/lo.ts`. Do not hardcode text in the component.

**Change the poll interval.** Edit `const REFRESH_MS = 60_000;` (line 19). This is the milliseconds between fetches.

**Show more fields on a row.** Rows are rendered in the `items.map(...)` block (around lines 78–112). Each item `n` already has `n.amount`, `n.currency`, `n.date`, `n.invoice_number` available (see `AdminNotification` in `src/lib/types.ts`). Add another line inside the `<div style={{ flex: 1 }}>` block, e.g. show the due date:
```tsx
{n.date && <Text type="secondary" style={{ fontSize: 12 }}>{new Date(n.date).toLocaleDateString()}</Text>}
```

**Change where a click goes / add an action.** The row `onClick` (line 81) navigates to `/companies/${n.tenant_id}`. To route invoice alerts straight to billing instead, branch on `n.type` / `n.invoice_id`. To add a real button (e.g. a "Mark paid" quick action), put a `<Tooltip title={...}><Button aria-label={...} .../></Tooltip>` in the row and call `e.stopPropagation()` in its handler so it does not also trigger the row navigation. Always give the button an `aria-label` and wrap it in `Tooltip` for accessibility.

**Add a new notification type (read side).** This is mostly backend work in `internal/platform/admin/notifications.go`:
1. Add a constant, e.g. `NotifyTrialEnding = "trial_ending"`.
2. Add a repository method (a new query following `SuspendedTenants` / `ExpiringSubscriptions` as templates).
3. In `Service.AdminNotifications`, call it and `append` `AdminNotification{ Type: NotifyTrialEnding, Severity: ..., TenantID, TenantName, Message }` to `items`.
4. Frontend: add the string to the `type` union in `src/lib/types.ts` (line 161). The bell renders any item generically (severity icon + name + message), so no other frontend change is needed unless you want a special icon — then branch on `n.type` where the icon is chosen (lines 96–104).

**Restyle with theme tokens (not inline hex).** The component already uses `theme.useToken()` and tokens like `token.colorError`, `token.colorWarning`, `token.colorBgElevated`, `token.colorBorderSecondary`. Keep doing this. If you need the brand indigo, use `token.colorPrimary` (set to `#6366F1` in `src/theme/themeConfig.ts`) rather than typing `#6366F1` inline.

**Change the badge / dropdown size.** Badge is the `<Badge count={items.length} ...>` (line 123). Dropdown width and max height are the inline `width: 340` / `maxHeight: 420` on the menu `<div>` (lines 47–48).

## Gotchas

- **Auth is required.** The bell uses the shared `api` client, which attaches the admin Bearer token and auto-refreshes on 401 (`src/lib/api.ts`). If the token is fully invalid the client redirects to `/login`. The endpoint is under the admin group, so a non-admin token will not get data.
- **Errors are silent.** `fetchNotifications` swallows all errors (`catch { /* non-critical */ }`). A backend outage or 500 shows no error to the user — the badge just stops updating and keeps the last value. When debugging "no notifications", check the network tab, not the UI.
- **No real-time push.** Updates arrive only on the 60s poll (or first mount). A newly-overdue invoice can take up to a minute to appear.
- **Full list, no pagination.** The backend returns every matching alert in one array (no `page` / `per_page`). If a platform ever has many overdue invoices, the list and dropdown could grow long — the dropdown scrolls (`overflowY: "auto"`, `maxHeight: 420`) but nothing caps the item count.
- **Computed live, not stored.** There is no notifications table and no read/unread state. The list is recomputed from `invoices`, `tenants`, and `subscriptions` on every request, so items disappear on their own once the underlying condition is fixed (invoice paid, tenant reactivated, subscription renewed).
- **Messages are English-only.** `n.message` comes pre-formatted from Go; the Lao locale does not translate it. Only `title` and `empty` are localized.
- **`count` vs `items.length`.** The response includes `count`, but the frontend ignores it and uses `items.length` for both the badge and header tag. They should always match, but if you change the backend to cap `items`, update the badge logic too.
- **React key is the array index** (`key={i}` on line 80). Harmless for a read-only list, but do not rely on it if you later add in-place edits/removal.
