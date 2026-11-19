# Dashboard (Stats & Charts)

## Overview

The Dashboard is the first screen a super-admin sees after login. It gives a one-glance summary of the whole platform: how many companies (tenants) exist and how many are active or suspended, the total number of users, an invoice/billing summary, two bar charts (monthly income and company value by plan), and a short list of the most recently created companies.

Everything on this page is read-only. The super-admin does not edit anything here — the page just fetches aggregate numbers from the control-plane API and displays them as stat cards and charts.

## Screens & routes

| Route | What the user sees |
|-------|--------------------|
| `/` (the dashboard home) | The page at `src/app/(dashboard)/page.tsx`. Four company/user stat cards, four invoice stat cards, two `BarChart`s (Monthly Income, Company Value by Plan), and a "Recent Activity" list of the 5 newest tenants. |

The route is the index of the `(dashboard)` route group, so the URL is just `/`. While data loads, a centered `<Spin>` is shown; if the fetch fails, the page silently stays in loading/empty state (the `catch` block does nothing on purpose).

## Key files

| File | Responsibility |
|------|----------------|
| `src/app/(dashboard)/page.tsx` | The dashboard page. Fetches stats + recent tenants, renders stat cards, charts and recent list. |
| `src/components/charts/BarChart.tsx` | Custom dependency-free SVG bar chart used for both charts. |
| `src/components/NotificationBell.tsx` | Alert bell in the header (polls `/admin/notifications` every 60s). Not part of the dashboard body, but shares the same API client. |
| `src/lib/api.ts` | Axios client. Adds the Bearer token, auto-refreshes on 401. |
| `src/lib/endpoints.ts` | Endpoint constants (`ADMIN_ENDPOINTS.STATS`, `.TENANTS`, `.NOTIFICATIONS`). |
| `src/lib/types.ts` | `DashboardStats` type (matches the backend JSON). |
| `internal/platform/admin/stats.go` (backend) | Go handler `DashboardStats` for `GET /api/v1/admin/stats`, plus the SQL that builds the numbers. |
| `internal/platform/admin/handler.go` (backend) | `RegisterRoutes` for the tenant/recent-companies list (`GET /api/v1/admin/tenants`). |

## Data flow

```
DashboardPage (page.tsx)
  useEffect → Promise.all([
     api.get(ADMIN_ENDPOINTS.STATS,   { params:{ months:6 } })   →  GET /api/v1/admin/stats
     api.get(ADMIN_ENDPOINTS.TENANTS, { params:{ per_page:5 } }) →  GET /api/v1/admin/tenants
  ])
        │  (axios, Bearer token added by request interceptor)
        ▼
  Go admin Handler.DashboardStats (stats.go)
        │  Service.DashboardStats → Repository SQL (CompanyCounts, CountAllUsers,
        │  MRRByPlan, MonthlyIncome, BillingStats)
        ▼
  control DB (tenants, users, subscriptions, packages, invoices)
        │
        ▼  { success:true, data:{...}, error:null }
  setStats(...) / setRecent(...) → cards + <BarChart/> re-render
```

On mount, `page.tsx` fires both requests in parallel with `Promise.all`. The stats request builds all numbers server-side in `Service.DashboardStats` from several SQL queries over the control DB. The response is unwrapped as `statsRes.data.data` (the `data` field of the standard envelope) and stored in React state; the charts are fed by mapping `stats.monthly_income` and `stats.mrr.by_plan` into `BarChart` data.

## API contract

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/v1/admin/stats?months=6` | Aggregate KPIs for the dashboard (companies, users, invoices, MRR, monthly income). `months` clamped to 1–24, default 6. |
| GET | `/api/v1/admin/tenants?per_page=5` | Recent companies list for "Recent Activity". |
| GET | `/api/v1/admin/notifications` | Alert items for the header bell (used by `NotificationBell`, not the dashboard body). |

All responses use the standard envelope: `{ success, data, error, meta }`. On success `data` holds the payload; on error `data` is omitted and `error` (`{ code, message, details? }`) is present. The frontend always reads `res.data.data`.

The `data` shape for `/admin/stats` (see `DashboardStats` in `src/lib/types.ts` and `DashboardStatsResponse` in `stats.go`):

```
{
  companies:      { total, active, suspended, trial },   // numbers
  users_total:    number,
  invoices:       BillingStats,                           // total_count, total_amount, paid_amount, outstanding_amount...
  mrr:            { currency, total, by_plan: [{ plan, companies, amount }] },
  monthly_income: [{ month: "YYYY-MM", label: "Mar", amount }]
}
```

All money values are integers in the smallest currency unit (LAK, no decimals) — format with `formatPrice` / the `money()` helper.

## i18n

Dashboard strings live under the top-level `dashboard` key in `src/i18n/en.ts` and `src/i18n/lo.ts` (e.g. `dashboard.totalCompanies`, `dashboard.monthlyIncome`, `dashboard.companyValue`, `dashboard.mrr`). Some cards reuse the `billing.*` keys (invoice cards) and the `plans.*` map (plan names via the `planLabel` helper).

To add or change a label: edit BOTH `en.ts` and `lo.ts` — add the same key to each file (English text in `en.ts`, Lao text in `lo.ts`), then use it in the page as `t.dashboard.yourKey`. If a key exists in only one file, the type of the `t` object will not match and TypeScript will complain.

## Customize it

**Add a new stat card.** In `src/app/(dashboard)/page.tsx`, copy one of the `<Col xs={24} sm={12} lg={6}><Card>…</Card></Col>` blocks inside the relevant `<Row>` (company overview around lines 89–130, invoice summary around 136–175). Set `title={t.dashboard.yourKey}`, `value={stats.yourField}`, and a `prefix` icon from `@ant-design/icons`. If the value is new, first add the field to the backend `DashboardStatsResponse` (`stats.go`) and to `DashboardStats` in `src/lib/types.ts`. Four cards fill one row (each is `lg={6}` = 6/24); add a fifth and it wraps to the next line.

**Add a new chart.** The charts live in the "Charts" `<Row>` (around lines 178–211). Copy a `<Col xs={24} lg={12}><Card title={...}><BarChart .../></Card></Col>` block. Feed `BarChart` a `data` array of `{ label, value, sublabel? }`:
```tsx
<BarChart
  data={stats.yourSeries.map((d) => ({ label: d.label, value: d.amount }))}
  color={token.colorPrimary}
  formatValue={moneyShort}
/>
```
`BarChart` (`src/components/charts/BarChart.tsx`) is a plain SVG — no chart library. Props: `data`, `color` (defaults to `token.colorPrimary`), `height` (default 240), `formatValue` (formats the number label above each bar). An optional `sublabel` on a datum renders a small second line under the x-axis label (used by the "by plan" chart to show company counts). Two charts per row (`lg={12}` each); use `lg={8}` for three-across.

**Change a label.** Edit the key under `dashboard` in both `src/i18n/en.ts` and `src/i18n/lo.ts` (see i18n section). Do not hardcode text in the JSX — use `t.dashboard.*`.

**Restyle using the theme token instead of inline hex.** Colors already come from `theme.useToken()` — use `token.colorPrimary`, `token.colorSuccess`, `token.colorWarning`, `token.colorError`, `token.colorTextSecondary`, etc. The brand indigo `#6366F1` is defined once in `src/theme/themeConfig.ts` as `colorPrimary`; never paste the hex into a component — read `token.colorPrimary` so a theme change flows everywhere (including inside `BarChart`).

**Change the monthly-income range.** The page requests `{ months: 6 }` (line 40). Change that number; the backend clamps it to 1–24 (`stats.go`, `DashboardStats` handler). The series always ends at the current month and fills empty months with zero.

**Change how many recent companies show.** The tenants request uses `{ per_page: 5 }` (line 44). Increase it to show more rows in "Recent Activity".

**Add a value formatter.** `moneyShort` (lines 68–72) turns large numbers into `15.0M` / `250K` for the chart labels; `money` (line 66) formats full currency for the cards. Add or adjust these helpers rather than formatting inline.

## Gotchas

- **Auth is required.** Every request goes through `src/lib/api.ts`, which attaches the admin Bearer token and, on a 401, tries a token refresh once, then redirects to `/login`. There is no per-field permission check on the dashboard itself — access is controlled by being an authenticated super-admin. The `/admin/*` routes are mounted behind the admin auth middleware on the backend.
- **Errors are swallowed.** The dashboard's `fetch` has an empty `catch` (line 48). If `/admin/stats` fails, the user sees the loading spinner replaced by nothing meaningful (the page early-returns while `!stats`) — there is no error toast. When debugging a blank dashboard, check the network tab, not the UI.
- **Recent companies is a small fixed page, not full data.** It fetches only `per_page: 5` from `/admin/tenants`; it is not a paginated table. The stats numbers themselves are computed server-side (SQL aggregates), so the client never loads the full tenant/invoice lists for the KPIs — only the 5-row recent list is a client fetch.
- **Money is integer minor units.** All `amount`/`total`/`paid_amount` values are `BIGINT` LAK with no decimals. Always run them through `money()` / `formatPrice`; do not divide or treat as float.
- **`BarChart` scales to the tallest bar, not to zero-based fixed axis.** `max = Math.max(1, ...values)`, so a single dominant value flattens the others. There is no y-axis or gridlines by design — it is a lightweight summary chart, not an analytics-grade one. Bars with value 0 render nothing (no label); very small non-zero bars are floored to 2px so they stay visible.
- **`monthly_income.label` comes from the backend** (Go `time.Format("Jan")`, English month abbreviations). These labels are not run through i18n, so they stay English even in the Lao UI.
