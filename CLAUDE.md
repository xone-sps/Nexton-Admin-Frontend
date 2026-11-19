# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Standalone **super-admin console** for the Nexton multi-tenant HRM SaaS. Served at
`admin.nexton.work`. It manages tenants (companies), subscription packages/modules,
platform staff & RBAC, and billing/invoicing — all by talking to the Go control-plane API.
It was extracted from the embedded panel at `Nexton-Backend/admin/`; the migration/scale-up
plan lives in `PLAN.md` (read it before large features — it lists backend API gaps that block
admin work).

Sibling projects under `/Users/xone/software/Nexton/`:
- `Nexton-Backend/` — Go/Echo API; control-plane + database-per-tenant. **The API this app consumes.**
- `Nexton-Company-Frontend/` — tenant-facing HR app served at `*.nexton.work`.

## Commands

```bash
npm run dev     # dev server on port 3001
npm run build   # production build (output: "standalone")
npm start       # serve the built app on port 3001
npm run lint    # eslint (next core-web-vitals + typescript configs)
```

No test runner is configured. Typecheck via `npx tsc --noEmit` (strict mode is on).

Requires `.env.local` (see `.env.example`): `NEXT_PUBLIC_API_URL` (backend base, no trailing
slash — the client appends `/api/v1`) and `NEXT_PUBLIC_TENANT_ROOT_DOMAIN`.

## Stack

Next.js 16 (App Router) · React 19 · TypeScript (strict) · Ant Design **v6** · Axios ·
js-cookie · bespoke i18n. Tailwind v4 is installed but barely used — styling is AntD tokens +
inline styles, not utility classes. `@/*` path alias → `src/*`.

## Architecture

### API layer — `src/lib/`
- **`api.ts`** — the single axios instance (`baseURL = ${NEXT_PUBLIC_API_URL}/api/v1`). Owns all
  token logic: a request interceptor attaches the bearer, a response interceptor does
  **401 → refresh → retry once** (`_retry` flag), and on refresh failure clears tokens and
  `window.location.href = "/login"`. Auth endpoints are excluded from the refresh path.
  Import `api` for every backend call; never construct a second axios instance.
- **Tokens** live in a non-httpOnly cookie *and* an in-memory `currentAccessToken`
  (`nexton_admin_*` keys, `constants.ts`). Use `setAdminAuthTokens` / `clearAdminAuthTokens` /
  `hasAdminAuthSession` — do not touch cookies directly.
- **`endpoints.ts`** — every backend path as a const/factory, grouped (`AUTH_`, `ADMIN_`,
  `PLATFORM_USER_`, `BILLING_`). Add new routes here, not inline in components.
- **`types.ts`** — mirrors the backend response shapes. Everything is wrapped in the envelope
  `ApiResponse<T> = { success, data, error, meta? }`, so read responses as `res.data.data`
  (and `res.data.meta` for pagination). `PaginationMeta` is `{ page, per_page, total, total_pages }`.

### Auth & routing
- **`hooks/useAuth.ts`** — `login` / `logout` / `user` / `loading`. After login it fetches
  `/auth/me` and **rejects the session if the user lacks an admin role** (`ADMIN_ROLES` in
  `constants.ts`: superadmin, admin, support, billing). Backend mints a `nexton.admin`-audience
  JWT with its own signing secret, distinct from tenant/portal tokens.
- **Route protection is client-side only** — there is **no Next middleware**. The
  `(dashboard)/layout.tsx` redirects to `/login` when `!user` after loading. Route groups:
  `(auth)/login` (unauthenticated) and `(dashboard)/*` (everything else, wrapped in the sider
  shell). Nav items and actions are further gated per-role in the UI (e.g. `platform-users` is
  superadmin-only; see `PLATFORM_USER_ADMIN_ROLES`).

### Providers & theming
- `app/providers.tsx` wraps everything in `I18nProvider` → AntD `ConfigProvider` (theme) →
  AntD `App` (needed for the static `message`/`notification`/`modal` APIs to pick up theme/context).
- `theme/themeConfig.ts` — the AntD v6 theme. **Indigo `#6366F1`** primary is deliberate, to
  distinguish this console from the company panel. Dark sider (`#111827`).

### i18n — `src/i18n/`
- Hand-rolled, no library. `lo.ts` is the **source of truth for the key shape**
  (`TranslationKeys` is derived from it via `typeof`); `en.ts` must match that shape. Default
  locale is **English**, persisted to `localStorage` (`nexton_admin_locale`). Consume via
  `const { t } = useI18n()` and read nested keys like `t.nav.dashboard`. When you add a UI string,
  add it to **both** `lo.ts` and `en.ts` or the build breaks on the type mismatch.

### Pages — `src/app/(dashboard)/`
`page.tsx` (dashboard KPIs/charts) · `companies` + `companies/[id]` (Overview/Users/Subscription
tabs) · `packages` · `billing` · `platform-users` · `settings`. Data is fetched directly through
`api` in client components — there is **no server-state library yet** (adding TanStack Query is a
planned change in `PLAN.md`; check whether it's landed before assuming a query cache exists).

## Conventions

- **Forms**: use AntD `Form` + `useFormSubmittable(form)` (`lib/useFormSubmittable.ts`) to drive a
  disabled-until-valid submit button. On submit error, call `applyApiErrorToForm(err, form)` first
  (maps a backend `VALIDATION_ERROR` `details` map onto field errors) and fall back to a toast with
  `getApiErrorMessage(err, fallback)` when it returns false (`lib/apiError.ts`).
- **Tables**: spread `defaultPagination(t)` (`lib/pagination.ts`) for consistent page size / total.
  Note pagination is currently **client-side** (full lists are fetched) — a known scale gap.
- **Formatting helpers** (`lib/format.ts`): `formatPrice` (default currency `LAK`), `slugify`,
  `fieldRequired`. Shared small components live in `src/components/` (`SlugBadge`, `SearchInput`,
  `NotificationBell`, `BankAccountsManager`, charts, billing panel).
