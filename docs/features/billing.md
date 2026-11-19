# Billing & Invoices

## Overview

The Billing feature is where a super-admin manages what tenant companies owe for their Nexton subscription. From one page they see every invoice across all tenants, filter by status or month, and act on each invoice: record a payment ("mark paid"), download a PDF, or void it. Summary cards at the top show total billed, paid, and outstanding money for the selected month.

Billing also drives the subscription lifecycle. From a single company's page (`TenantBillingPanel`) an admin can generate this period's invoice or renew the subscription for another month. The "Run renewals" button triggers a batch pass that renews all due subscriptions and marks overdue invoices `past_due` (which suspends the tenant until they pay).

## Screens & routes

| Route | What the user sees |
|-------|--------------------|
| `/billing` (`src/app/(dashboard)/billing/page.tsx`) | Global invoice list with server-side pagination, status + month filters, 4 stat cards, a "Run renewals" primary button, and per-row actions (mark paid, export PDF, void). |
| `/companies/[id]` (embeds `TenantBillingPanel`) | Per-tenant billing panel: subscription summary (price, current period, next renewal), "Generate invoice" and "Renew" buttons, and that tenant's invoices only. |

The invoice number column links to the invoice's company via `/companies/{tenant_id}`.

## Key files

| File | Responsibility |
|------|----------------|
| `src/app/(dashboard)/billing/page.tsx` | Main billing page: fetch/filter/paginate invoices, stats cards, mark-paid modal, void, run-renewals, PDF download. |
| `src/components/billing/TenantBillingPanel.tsx` | Per-tenant embedded panel: generate-invoice, renew, and tenant-scoped invoice table. |
| `src/components/billing/InvoiceStatusTag.tsx` | Maps `InvoiceStatus` → Ant Design `Tag` color and translated label. |
| `src/lib/format.ts` | `formatPrice(amount, locale, currency)` — money display via `Intl.NumberFormat`. |
| `src/lib/endpoints.ts` | `BILLING_ENDPOINTS` + `ADMIN_ENDPOINTS.TENANT_INVOICES` path constants. |
| `src/lib/api.ts` | Axios client: base URL, bearer-token injection, 401 auto-refresh. |
| `src/lib/types.ts` | `Invoice`, `InvoiceStatus`, `PaymentMethod`, `BillingStats`, `Payment` types. |
| `internal/platform/admin/billing_handler.go` | Go HTTP handlers + route registration for all billing endpoints. |
| `internal/platform/admin/billing_service.go` | Business logic: generate, mark-paid, void, renew, run-renewals, stats. |
| `internal/platform/admin/billing_pdf.go` | Server-side invoice PDF rendering (fpdf). |
| `internal/platform/admin/billing_types.go` | Request DTOs (`MarkPaidRequest`, `VoidInvoiceRequest`, `ListInvoicesQuery`). |

## Data flow

```
User clicks "Mark paid" in the table
        │
        ▼
page.tsx submitMarkPaid()
        │  api.post(BILLING_ENDPOINTS.MARK_PAID(id), { method, reference })
        ▼
src/lib/api.ts  (axios: adds Bearer token, baseURL /api/v1)
        │  POST /api/v1/admin/billing/invoices/:id/mark-paid
        ▼
billing_handler.go  MarkInvoicePaid  →  billing_service.go  MarkInvoicePaid
        │  writes payment + invoice status
        ▼
Control DB (invoices, payments, tenants, subscriptions)
        │
        ▼
JSON { success, data: <InvoiceResponse>, error, meta }
        │
        ▼
page.tsx: message.success + refresh() re-fetches list & stats
```

The frontend never touches SQL — it only calls REST endpoints through the shared axios instance. Every response is the standard envelope `{ success, data, error, meta }`; list endpoints put pagination in `meta`. After any mutating action (mark-paid, void, renew, generate, run-renewals) the UI calls `refresh()` to re-fetch the invoice list and stats.

## API contract

All paths are under the axios base `/api/v1`. Responses use the envelope `{ success, data, error, meta }`; on error `data` is omitted and `error` holds `{ code, message, details? }`.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/admin/billing/stats` | Aggregate figures (total/paid/outstanding) for the `from`/`to` month filter → `data: BillingStats`. |
| GET | `/admin/billing/invoices` | Paginated invoice list. Query: `page`, `per_page`, `status`, `from`, `to`, `tenant_id`. Pagination in `meta`. |
| GET | `/admin/billing/invoices/:id` | Single invoice with its payments → `data: Invoice`. |
| GET | `/admin/billing/invoices/:id/pdf` | Invoice PDF (binary `application/pdf`, `Content-Disposition: attachment`) — fetched with `responseType: "blob"`. |
| POST | `/admin/billing/invoices/:id/mark-paid` | Record payment. Body: `{ method?, reference?, amount?, bank_account_id? }`. 409 `INVOICE_NOT_PAYABLE` if already paid/void. |
| POST | `/admin/billing/invoices/:id/void` | Void an invoice. Body: `{ reason? }`. 409 `INVOICE_NOT_VOIDABLE` if already paid. |
| POST | `/admin/billing/subscriptions/:id/generate-invoice` | Create this period's invoice (idempotent → `data.created`). 422 `NO_PACKAGE_PRICE` if package has no price. |
| POST | `/admin/billing/subscriptions/:id/renew` | Advance one month + generate next invoice. |
| POST | `/admin/billing/run-renewals` | Batch pass: renew all due subs, flip overdue → `past_due`, suspend non-payers → `data: { renewed, invoiced, past_due, suspended }`. |
| GET | `/admin/tenants/:id/invoices` | One tenant's invoices (used by `TenantBillingPanel`, called with `per_page: 100`). |

Note: the Go handler also registers `GET /admin/billing/payments-report`, which the frontend does not currently call.

## i18n

All billing strings live under the top-level **`billing`** key in `src/i18n/en.ts` and `src/i18n/lo.ts` (status labels under `billing.statuses`, payment methods under `billing.methods`). Shared labels like `t.common.status`, `t.common.actions`, `t.common.refresh` live under `common`.

To add or change a label, edit **both** files and keep the key names identical — the type comes from `src/i18n/lo.ts` (`TranslationKeys`), so a key present in one file but missing in the other is a TypeScript error. Example: to rename "Mark paid", change `billing.markPaid` in `en.ts` and its Lao equivalent in `lo.ts`.

## Customize it

**Add a table column** — edit the `columns` array in `page.tsx` (around line 217) and/or `TenantBillingPanel.tsx` (line 172). Add a `{ title: t.billing.yourLabel, dataIndex: "your_field", key: "your_field", render: ... }`. Make sure `your_field` exists on the `Invoice` type in `src/lib/types.ts` and is returned by `toInvoiceResponse` in `billing_service.go`.

**Change a label** — see the i18n section: edit `billing.*` in both `en.ts` and `lo.ts`. Never hardcode English strings in the components; always use `t.billing.*`.

**Change / add form validation** — the mark-paid form is a plain Ant `Form` (`page.tsx` line 452). Add a `rules={[{ required: true, message: t.billing.something }]}` to the `Form.Item`. The real validation is server-side in `billing_types.go` `MarkPaidRequest` (e.g. `method` must be `oneof=manual bank_transfer cash other`, `reference` `max=255`) — update the struct tags there too if you add fields.

**Add a search or filter** — the page already does server-side filtering. Add state (like `status`/`month`), a control in the filter row (`page.tsx` line 384), and pass the value into the `params` object of `fetchInvoices` (line 87). The backend reads new query params in `ListInvoices` (`billing_handler.go` line 63) → `ListInvoicesQuery`. Remember to `setPage(1)` when a filter changes.

**Add an action button** — add a `Button` inside the actions column `Space` (`page.tsx` line 267). Wrap it in a `<Tooltip title={t.billing.yourAction}>`, give icon-only buttons an `aria-label`, and gate it with a `disabled` condition like the existing `payable` check. Wire `onClick` to a handler that calls `api.post(...)` then `refresh()`.

**Restyle with the theme token** — the indigo brand color `#6366F1` is defined once as `colorPrimary` in `src/theme/themeConfig.ts`. Prefer `type="primary"` on buttons (already themed) over inline `style={{ color: "#6366F1" }}`. The stat-card icons in `page.tsx` (lines 355, 369, 377) currently use inline hex — replace with theme tokens or the `token.colorPrimary` from `theme.useToken()` for consistency.

**Change page size / pagination** — the default is `DEFAULT_TABLE_PAGE_SIZE = 10` in `src/lib/constants.ts`, used as the initial `perPage` state. The `/billing` table is true server-side pagination: `onChange` sets `page`/`perPage`, which re-runs `fetchInvoices` with `page` + `per_page` params, and `total` comes from `meta.total`. To change the default, edit the constant. `TenantBillingPanel` instead fetches up to 100 rows once and paginates client-side (`pageSize: 10`).

**Add a field to the mark-paid / generate flow** — add a `Form.Item` in the modal (`page.tsx` line 452), include it in the `MarkPaidValues` type (line 50), pass it in the `api.post` body of `submitMarkPaid`, then add the JSON field + validation tag to `MarkPaidRequest` in `billing_types.go` and consume it in `MarkInvoicePaid` (`billing_service.go`). Note the backend already accepts `amount` and `bank_account_id` that the current UI does not send.

## Gotchas

- **Auth / permissions**: every request goes through the shared axios instance (`src/lib/api.ts`), which injects the admin bearer token and auto-refreshes on 401 (redirecting to `/login` if refresh fails). These are super-admin console endpoints under `/admin/*`; there is no per-invoice permission check in the UI beyond being logged in.
- **Money is BIGINT minor units**: `amount`/`currency` are stored as whole numbers in the smallest unit (LAK has no decimals). Always render with `formatPrice(amount, "en-US", currency)` — never do your own math or formatting. The PDF has its own `money()` formatter in `billing_pdf.go`.
- **`payable` gate**: mark-paid and void are only enabled when status is `open` or `past_due`. The server enforces this too — mark-paid on a paid/void invoice returns 409 `INVOICE_NOT_PAYABLE`, and voiding a paid invoice returns 409 `INVOICE_NOT_VOIDABLE`.
- **Two different pagination models**: `/billing` uses proper **server-side** pagination (sends `page` + `per_page`, trusts `meta.total`). `TenantBillingPanel` does **client-side** — it fetches `per_page: 100` in one call and paginates in the browser. A tenant with more than 100 invoices will silently miss the rest in the panel.
- **Stats vs. list filters**: the stat cards use only the month filter (`from`/`to`), not the status filter, so the breakdown stays complete. Stats fetch failures are swallowed on purpose (`fetchStats` ignores errors) since they are non-critical.
- **Run renewals has side effects**: it can suspend tenants for non-payment (dropping their DB connection). It is a manual trigger of the same batch the worker runs — do not treat it as a harmless refresh.
- **PDF download**: fetched as a `blob` and triggered via a temporary `<a>` element; the filename is `${invoice_number}.pdf`. Non-Latin tenant names are stripped to `?` in the PDF because the core fonts are Latin-1 only (`latin()` in `billing_pdf.go`).
- **Idempotent generate**: "Generate invoice" returns the existing invoice with `created: false` if this period already has one — the UI shows `generateExists` instead of `generateSuccess`.
