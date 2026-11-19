# Companies (Tenants)

## Overview

A super-admin uses this feature to manage every customer company (called a "tenant") on the Nexton platform. From the list screen they see all companies with quick stats (total, active, suspended, total users), search and filter them, and create a new one. Creating a company is a heavy operation: the backend provisions a dedicated PostgreSQL database, runs all tenant migrations, creates the first admin user, creates a subscription with the plan's modules, and seeds RBAC (roles + permissions) — all in one call.

From the detail screen the super-admin inspects a single company, edits its profile, uploads a logo, suspends/activates it, changes its plan, manages its users, and views subscription/billing. Each company is reachable at its own subdomain (e.g. `slug.nexton.work`).

## Screens & routes

| Route | File | What the user sees |
|-------|------|--------------------|
| `/companies` | `src/app/(dashboard)/companies/page.tsx` | Stat cards, a filter bar (search + status + industry + created-date range), and a table of all companies. A "New Company" button opens a right-side Drawer with the create form. |
| `/companies/[id]` | `src/app/(dashboard)/companies/[id]/page.tsx` | Header with logo/name/slug and a Back button, then a `Tabs` card with three tabs: **Overview**, **Users**, **Subscription**. Three modals live here (Add/Edit User, Edit Company, Change Plan). |

### Detail page tab structure (`[id]/page.tsx`, ~979 lines)

The whole page is one client component. The three tabs are defined inline in the `Tabs` `items` array (starts around line 458). This is where you edit tab content:

- **Overview** (`key: "overview"`, ~line 459): an Ant `Descriptions` grid (name, slug, tenant domain with open/copy buttons, status, plan, database name, created date, industry, company size, about) plus Edit and Suspend/Activate action buttons.
- **Users** (`key: "users"`, ~line 628): an "Add User" button and a `Table` of tenant users (`userColumns`, defined ~line 335). Users are lazy-loaded — `handleTabChange` (line 329) only calls `fetchUsers()` the first time the Users tab is opened and the list is empty.
- **Subscription** (`key: "subscription"`, ~line 655): current plan with a "Change Plan" link, a grid of all modules showing active/inactive per the plan, and the `<TenantBillingPanel>` component (`src/components/billing/TenantBillingPanel`).

The modals are rendered after the `Card`, near the bottom of the file: Add/Edit User (~line 752), Edit Company (~line 835), Change Plan (~line 942).

## Key files

| File | Responsibility |
|------|----------------|
| `src/app/(dashboard)/companies/page.tsx` | List page: fetch tenants + packages, stats, filters, table, create Drawer. |
| `src/app/(dashboard)/companies/[id]/page.tsx` | Detail page: Overview/Users/Subscription tabs, edit/status/plan/user modals, logo upload. |
| `src/lib/companyProfile.ts` | Shared option keys: `INDUSTRY_KEYS`, `SIZE_KEYS`, `LOGO_ACCEPT` (allowed logo MIME types). |
| `src/components/SlugBadge.tsx` | Small `<code>` badge that renders a slug with theme-token styling. |
| `src/components/SearchInput.tsx` | Reusable search box (magnifier prefix, `allowClear`, max width 320). |
| `src/lib/endpoints.ts` | `ADMIN_ENDPOINTS` constants (the real API paths used below). |
| `src/lib/api.ts` | Axios client. Base URL `${NEXT_PUBLIC_API_URL}/api/v1`, attaches Bearer token, auto-refreshes on 401. |
| `src/components/billing/TenantBillingPanel` | Subscription/billing UI embedded in the Subscription tab. |
| `internal/platform/admin/handler.go` (backend) | Registers and handles all `/admin/tenants` routes. |
| `internal/platform/admin/service.go` (backend) | `CreateTenant` provisioning steps (DB, migrations, admin user, subscription, RBAC). |
| `internal/platform/admin/tenant_logo.go` (backend) | Multipart logo upload (`POST /admin/tenants/:id/logo`). |
| `internal/platform/admin/types.go` (backend) | Request/response DTOs and validation tags. |

## Data flow

```
[Create Company form]                    [Go control-plane API]           [Databases]
  page.tsx handleCreate()                  handler.go CreateTenant           control DB
        |                                          |                            |
        |  api.post(ADMIN_ENDPOINTS.TENANTS)       |                            |
        |----------------------------------------->|                            |
        |     POST /api/v1/admin/tenants           |  service.CreateTenant():   |
        |                                          |   1. insert tenant row --->|
        |                                          |   2. ProvisionDatabase --->| new tenant DB
        |                                          |   3. run tenant migrations |
        |                                          |   4. create admin user     |
        |                                          |   5. subscription+modules  |
        |                                          |   6. SeedTenantRBAC        |
        |<-----------------------------------------|                            |
        |   { success, data:{ id, ... } }          |                            |
        |                                          |                            |
        |  if logoFile: api.post(TENANT_LOGO(id))  |  UploadTenantLogo -> S3     |
        |----------------------------------------->|  UpdateTenantLogo row ---->|
        |                                          |                            |
   fetchTenants() reloads the list
```

The UI never talks to a tenant database directly — every action goes through the axios client (`src/lib/api.ts`) to the control-plane admin API, which owns provisioning and cross-DB work. On create, the logo is uploaded in a **second** request (multipart) because that endpoint is keyed by tenant id, which only exists after the first request returns. Every response uses the standard envelope `{ success, data, error, meta }`; the UI reads `data.data` and surfaces errors via `getApiErrorMessage` / `applyApiErrorToForm`.

## API contract

All paths are relative to `/api/v1`. Envelope is `{ success: boolean, data: T, error: {code,message,details}|null, meta?: {...} }`. List endpoints add `meta` pagination.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/admin/tenants` | List companies. UI calls with `?per_page=100`. Backend also supports `?page`, `?status`, `?search`. |
| POST | `/admin/tenants` | Create a company (provisions DB + migrations + admin user + subscription + RBAC). Returns `{ id, name, slug, plan, status, database_name, admin_user }`. |
| GET | `/admin/tenants/:id` | Get one company (detail, includes `subscription`, `logo_url`, `database_name`, profile fields). |
| PUT | `/admin/tenants/:id` | Update company. Body is any of `name`, `plan`, `status` (`active`/`suspended`/`trial`), `industry`, `company_size`, `about`. Used by Edit, Change-Plan, and Suspend/Activate. |
| GET | `/admin/tenants/:id/users` | List users of a company. |
| POST | `/admin/tenants/:id/users` | Create a user (`email`, `password`, `first_name`, `last_name`, `role`). |
| PUT | `/admin/tenants/:id/users/:userId` | Update a user (only changed fields are sent). |
| GET | `/admin/tenants/:id/roles` | List assignable roles (UI uses `value` as the role id in the user form). |
| POST | `/admin/tenants/:id/logo` | Upload logo, **multipart** field name `file`. Returns `{ logo_url }`. Max 2 MB; PNG/JPEG/WEBP/GIF/SVG only. |
| GET | `/admin/packages` | Plans (used to build the plan `<Select>` and module lists). |
| GET | `/admin/modules` | All modules (Subscription tab active/inactive grid). |

Note: the backend also exposes `POST /admin/tenants/:id/suspend` and `/activate`, but the frontend does **not** use them — it toggles status through `PUT /admin/tenants/:id` with `{ status }` instead.

## i18n

All strings for this feature live under the top-level **`companies`** key in `src/i18n/en.ts` and `src/i18n/lo.ts` (accessed in code as `t.companies.*`). Sub-objects: `t.companies.industries`, `t.companies.sizes`, `t.companies.roles`, `t.companies.placeholders`. A few shared strings come from other keys: `t.common.*`, `t.auth.email` / `t.auth.password`, `t.validation.*`, `t.packages.modulesCount`, `t.billing.*`, `t.dashboard.*` (the stat-card titles).

To add or change a label: edit **both** `en.ts` and `lo.ts` (add the same key to each with the English and Lao text), then reference it as `t.companies.yourKey`. The two files must keep the same shape or TypeScript will complain.

## Customize it

**Add a table column (list page).** Edit the `columns` array in `page.tsx` (starts ~line 195). Add an object `{ title: t.companies.yourLabel, dataIndex: "field", key: "field", render: ... }`. Make sure `field` exists on the `Tenant` type (`src/lib/types.ts`) and is returned by `GET /admin/tenants`. For a user-table column, edit `userColumns` in `[id]/page.tsx` (~line 335).

**Change a label.** Change the value in `t.companies.*` in both `src/i18n/en.ts` and `src/i18n/lo.ts`. Do not hardcode text in the component.

**Change / add form validation.** Create form: `Form.Item` `rules` in `page.tsx` (name ~line 441, slug ~line 452 with pattern `/^[a-z0-9-]+$/`, admin_email/password ~line 563). User modal: rules in `[id]/page.tsx` (~line 765–802). Note the front-end only checks `min: 8` on password, but the backend uses a `strongpassword` validator (see Gotchas) — keep them in sync if you tighten one.

**Add a search or filter (list page).** State is declared near the top of `page.tsx` (`search`, `statusFilter`, `industryFilter`, `dateRange`). Add a new `useState`, add its control inside the filter `<div>` (~line 362), and add the matching condition inside the `filteredTenants` `useMemo` (~line 121). Filtering is client-side over the already-fetched array.

**Add an action button.** Follow the existing pattern: wrap the `Button` in a `Tooltip` and give it an `aria-label` (accessibility is enforced across this codebase). Example is the view button ~line 271 in `page.tsx`, or the Overview action buttons ~line 588 in `[id]/page.tsx`.

**Restyle using theme tokens, not hex.** Get tokens with `const { token } = theme.useToken();` (already done in both files) and use e.g. `token.colorPrimary`, `token.colorSuccess`, `token.colorError`, `token.colorTextTertiary`. The primary indigo `#6366F1` is defined once in `src/theme/themeConfig.ts` (`token.colorPrimary`). Never paste `#6366F1` inline — reference the token so a theme change propagates everywhere.

**Change page size / pagination.** The table uses `pagination={defaultPagination(t)}` (`src/lib/pagination.ts`) — edit that helper to change page size or controls. Remember the data is already fully in memory (see Gotchas), so this is purely client-side paging.

**Add a field to a create/edit drawer.** Add a `Form.Item name="your_field"` inside the create `<Form>` in `page.tsx` (~line 436) and/or the Edit Company modal in `[id]/page.tsx` (~line 845). Add the field to the `CreateCompanyFormValues` type (~line 50 of `page.tsx`), pre-fill it in `openEditModal` (~line 239), and add it to the backend `CreateTenantRequest` / `UpdateTenantRequest` in `internal/platform/admin/types.go` plus the service/repo write, or it will be silently dropped.

## Gotchas

- **The list is fetched all-at-once, not server-paginated.** `fetchTenants` calls `GET /admin/tenants` with `{ per_page: 100 }` and keeps everything in `tenants` state. All searching, status/industry/date filtering, sorting, and table pagination happen **client-side** over that array. If a customer ever has more than 100 companies, rows past 100 will simply not appear. To scale, switch to server-side pagination (pass `page`/`per_page`/`search`/`status` params and drive the table from `meta`).
- **Create is a multi-step, expensive backend operation.** `CreateTenant` provisions a database, runs migrations, creates the admin user, creates the subscription + modules, and seeds RBAC (`service.go` steps 1–6). It can take noticeably longer than a normal POST, and any failure triggers a `cleanup()` that deletes the half-created tenant. Distinct error codes come back: `SLUG_TAKEN`, `SLUG_RESERVED`, `EMAIL_TAKEN`, `PROVISION_FAILED`.
- **Logo upload is a separate request and can fail independently.** On create, if the tenant is made but the logo POST fails, the UI shows a warning (`t.companies.logoUploadLater`) and still counts the create as successful — the logo can be added later from the detail page. Upload is multipart, field name `file`, max 2 MB, MIME allow-list in `LOGO_ACCEPT` / backend `allowedLogoTypes`. If object storage isn't configured the backend returns `STORAGE_UNAVAILABLE` (503).
- **Password rule mismatch.** Frontend only requires `min: 8`; backend requires a `strongpassword` validator on both `CreateTenantRequest.AdminPassword` and `CreateUserRequest.Password`. A weak-but-8-char password passes the form and is rejected by the API — the error is surfaced via `applyApiErrorToForm`, so make sure new password fields are wired to the form for the error to land on the right field.
- **User edit sends only changed fields.** `handleUserSubmit` (~line 286) builds a partial payload by diffing against `editingUser`; an empty password field means "keep current" (`t.companies.keepCurrentPasswordHint`).
- **Status toggle uses PUT, not the dedicated endpoints.** Suspend/Activate call `PUT /admin/tenants/:id { status }`, not `/suspend` or `/activate`. If you add server-side suspend logic, put it behind the PUT handler or the UI won't hit it.
- **Database name is sometimes guessed on the client.** The Overview tab shows `tenant.db_name || nexton_${slug with - replaced by _}`. That fallback is a cosmetic guess; the authoritative value is `database_name` from `GET /admin/tenants/:id`.
- **Roles come from the API per tenant.** The user modal's role `<Select>` is populated from `GET /admin/tenants/:id/roles` and uses each role's `value` field as the id; while roles are still loading the select shows a loading state.
- **Auth/permissions.** Every request is a super-admin call carrying the admin Bearer token (`src/lib/api.ts`); a 401 triggers a silent token refresh and, on failure, redirects to `/login`. There is no per-super-admin permission gating in this UI — access is all-or-nothing based on being logged into the admin console.
