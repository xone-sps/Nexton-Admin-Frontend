# Nexton Admin Frontend — Developer Docs

Developer documentation for the **Nexton super-admin console** (`admin.nexton.work`) — the Next.js 16 + Ant Design v6 + TypeScript app that platform staff use to manage tenants, packages, billing, and platform users.

These docs are written to help you **understand a feature quickly and customize it safely**. Every feature guide has the same shape: what it does, the screens, the key files, the data flow, the exact API it calls, its i18n keys, a **“Customize it”** recipe section, and gotchas.

## Start here

- **[Architecture & Foundations](./architecture.md)** — project layout, running it locally, the API client + `401 → refresh → retry` flow, the auth model, the i18n system, theming, error handling, and the shared building blocks. **Read this first** if you are new to the codebase.

## Feature guides

| Feature | What it covers |
| --- | --- |
| **[Authentication & Session](./features/authentication.md)** | Login, JWT session, cookie storage, auto token refresh, route guard |
| **[Dashboard (Stats & Charts)](./features/dashboard.md)** | Landing KPIs from `/admin/stats`, charts, stat cards, notification bell |
| **[Companies (Tenants)](./features/companies.md)** | Tenant list + detail tabs (Overview / Users / Subscription), provisioning, logo upload |
| **[Packages & Modules](./features/packages.md)** | Subscription packages, module catalog, the id/key asymmetry, no-DELETE caveat |
| **[Platform Users (Staff & RBAC)](./features/platform-users.md)** | Platform staff accounts + roles (separate from tenant users), soft-delete rules |
| **[Billing & Invoices](./features/billing.md)** | Invoices, PDF export, mark-paid / void, subscription renewals, money formatting |
| **[Bank Accounts](./features/bank-accounts.md)** | Bank accounts shown on invoice PDFs, the single default-account rule |
| **[Notifications](./features/notifications.md)** | The top-bar bell, `/admin/notifications`, adding a notification type |
| **[Settings & Change Password](./features/settings.md)** | Change-password flow and the submit-when-valid form pattern |

## How these docs were generated

Each guide was drafted by reading the actual source in this repo and the Go control-plane API in `Nexton-Backend/internal/platform`. If code changes, update the matching guide in the same PR — treat the docs as part of the feature.

## Conventions when adding a feature (short version)

1. Add endpoints to `src/lib/endpoints.ts` — never inline URL strings.
2. Add labels to **both** `src/i18n/en.ts` and `src/i18n/lo.ts` — never hardcode English in JSX.
3. Use theme tokens from `src/theme/themeConfig.ts` — never inline hex colors.
4. Give every icon-only button an `aria-label` (wrap in a `Tooltip`).
5. Wrap API calls in `try/catch` and surface errors with `getApiErrorMessage` / `applyApiErrorToForm`.

See **[Architecture & Foundations](./architecture.md)** for the full version.
