# Architecture & Foundations

This document explains how the **Nexton Super-Admin Frontend** is built and how to work in it. It is a **Next.js 16** app (App Router) using **Ant Design v6** for UI, **TypeScript** everywhere, and **Tailwind v4** only lightly (mostly `globals.css`; almost all styling comes from the AntD theme). It talks only to the Nexton backend at `/api/v1`.

Read this before adding a page. All file paths below are real and relative to the repo root `/Users/xone/software/Nexton/Nexton-Admin-Frontend`.

---

## 1. Project Structure

Everything lives under `src/`. The App Router uses **route groups** — folders in parentheses like `(auth)` and `(dashboard)` — which organize routes and give each group its own `layout.tsx` **without** adding a segment to the URL. So `(dashboard)/companies/page.tsx` is served at `/companies`, not `/dashboard/companies`.

```
src/
├── app/                        # Next.js App Router
│   ├── layout.tsx              # Root layout (html/body, fonts, wraps <Providers>)
│   ├── providers.tsx           # I18nProvider + AntD ConfigProvider + <App>
│   ├── globals.css             # Tailwind v4 import + a few globals
│   ├── (auth)/                 # Public routes — no sidebar/chrome
│   │   ├── layout.tsx          # Pass-through layout: just returns children
│   │   └── login/page.tsx      # Login screen
│   └── (dashboard)/            # Authenticated routes — sidebar + header
│       ├── layout.tsx          # Sider + Header + auth gate + ErrorBoundary
│       ├── page.tsx            # Dashboard home ("/")
│       ├── companies/page.tsx
│       ├── companies/[id]/page.tsx
│       ├── packages/page.tsx
│       ├── billing/page.tsx
│       ├── platform-users/page.tsx   # superadmin-only
│       └── settings/page.tsx
├── components/                 # Reusable UI
│   ├── ErrorBoundary.tsx
│   ├── LanguageSwitch.tsx
│   ├── SearchInput.tsx
│   ├── SlugBadge.tsx
│   ├── Logo.tsx
│   ├── NotificationBell.tsx
│   ├── BankAccountsManager.tsx
│   ├── billing/                # InvoiceStatusTag, TenantBillingPanel
│   └── charts/                 # BarChart
├── hooks/
│   └── useAuth.ts              # Login / logout / current-user hook
├── lib/                        # Non-UI logic
│   ├── api.ts                  # axios client + 401→refresh→retry interceptor
│   ├── apiError.ts             # applyApiErrorToForm / getApiErrorMessage
│   ├── endpoints.ts            # Typed backend URL registry
│   ├── constants.ts            # Token cookie keys, roles, table sizes
│   ├── types.ts                # ApiResponse<T> + all domain types
│   ├── format.ts               # slugify, formatPrice, fieldRequired
│   ├── pagination.ts           # defaultPagination() AntD table config
│   ├── useFormSubmittable.ts   # Submit-when-valid gating hook
│   └── companyProfile.ts
├── i18n/                       # Internationalization
│   ├── context.tsx             # I18nProvider + useI18n()
│   ├── lo.ts                   # Lao strings — SOURCE OF TRUTH for the shape
│   └── en.ts                   # English strings — typed against lo's shape
└── theme/
    └── themeConfig.ts          # AntD ThemeConfig (indigo #6366F1)
```

**Rule of thumb:** UI goes in `components/`, page-level routes in `app/`, and anything reusable and non-visual (API calls, formatting, types) in `lib/`.

---

## 2. Running It Locally

The app runs on **port 3001** (the backend uses 8080; the tenant portal and other apps use other ports, so 3001 is fixed to avoid collisions).

**Scripts** (`package.json`):

| Command | What it does |
|---|---|
| `npm run dev` | `next dev -p 3001` — local dev server with hot reload |
| `npm run build` | `next build` — production build |
| `npm run start` | `next start -p 3001` — serve the production build |
| `npm run lint` | `eslint` |

**Environment variables** (`.env.example` — copy to `.env.local`):

| Variable | Purpose | Dev value |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Backend base URL, **no trailing slash**. The client appends `/api/v1`. | `http://localhost:8080` (prod: `https://api.nexton.work`) |
| `NEXT_PUBLIC_TENANT_ROOT_DOMAIN` | Root domain used to build tenant subdomain links (e.g. `thenice.nexton.work`). | `nexton.work` |

Only `NEXT_PUBLIC_*` vars exist — they are the only ones exposed to browser code by Next.js. There are no server-side secrets in this app.

**Quick start:**
```bash
cp .env.example .env.local   # then edit if needed
npm install
npm run dev                  # http://localhost:3001
```

**Deployment.** This frontend is **not** deployed from the backend `Makefile`. There is **no `make deploy-admin`** target — the backend's `make deploy` / `deploy-all` only ship the Go API + worker + infra (see `Nexton-Backend/Makefile`, whose `deploy-all` comment states: *"The admin console deploys from its own repo (Nexton-Admin-Frontend CD)"*). This repo deploys **independently on push via its own GitHub Actions CD**, and is served at **`admin.nexton.work`** behind the shared **nginx** reverse proxy on the DigitalOcean droplet (`209.97.165.92`). The backend CLAUDE.md confirms: `admin.nexton.work` → Super Admin Console (Next.js), separate repo, deploys via its own CD.

---

## 3. The API Client

All backend calls go through the single axios instance in `src/lib/api.ts`.

**baseURL.** Built once from the env var:
```ts
const API_BASE = process.env.NEXT_PUBLIC_API_URL || "http://localhost:8080";
const api = axios.create({ baseURL: `${API_BASE}/api/v1`, ... });
```
So a call to `api.get("/admin/tenants")` hits `http://localhost:8080/api/v1/admin/tenants`. **Never** put `/api/v1` in an endpoint string — it is already in the baseURL.

**Attaching the access token.** A request interceptor adds the bearer token to every outgoing call:
```ts
api.interceptors.request.use((config) => {
  const token = getAdminAccessToken();      // in-memory first, then cookie
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
```
`getAdminAccessToken()` returns the in-memory `currentAccessToken` if present, otherwise reads the cookie `nexton_admin_access_token`. This means after a page reload (memory is empty) the cookie still authenticates you.

**401 → refresh → retry flow.** A response interceptor transparently refreshes an expired access token and replays the failed request. Login and refresh endpoints are skipped (a 401 there is a real bad-credentials error, not an expired session), and `_retry` guards against infinite loops.

```
 Component            axios `api`              Backend
    |                     |                       |
    |-- api.get(/x) ----->|                       |
    |                     |-- GET /x (Bearer A) ->|
    |                     |<-------- 401 ---------|   access token expired
    |                     |                       |
    |          [interceptor: 401, not _retry,     |
    |           not auth endpoint, has refresh?]  |
    |                     |-- POST /auth/refresh ->|   (raw axios, refresh token)
    |                     |<---- 200 {access,ref} |
    |         [setAdminAuthTokens(...) — memory+cookie]
    |                     |-- GET /x (Bearer A') ->|   replay original request
    |                     |<-------- 200 ---------|
    |<---- resolved ------|                       |
    |                     |                       |
    |   (if no refresh token OR refresh fails:)   |
    |     clearAdminAuthTokens() + redirect /login|
```

**Response envelope.** Every backend response is the standard Nexton envelope, typed as `ApiResponse<T>` in `src/lib/types.ts`:
```ts
type ApiResponse<T> = {
  success: boolean;
  data: T;
  error: ApiError | null;   // { code, message, details? }
  meta?: PaginationMeta;    // { page, per_page, total, total_pages }
};
```
Because of this, after `const { data } = await api.get(...)`, **the real payload is `data.data`** (axios `data` → envelope, envelope `.data` → your object). You will see `data.data` throughout `useAuth.ts` and pages — that is why.

**Adding & calling a new endpoint.** Do not hardcode URL strings in pages. Add them to `src/lib/endpoints.ts` first, then import:

```ts
// src/lib/endpoints.ts
export const ADMIN_ENDPOINTS = {
  // ...
  ANNOUNCEMENTS: "/admin/announcements",
  ANNOUNCEMENT: (id: string) => `/admin/announcements/${id}`,   // param → function
} as const;
```
```ts
// in a page
import api from "@/lib/api";
import { ADMIN_ENDPOINTS } from "@/lib/endpoints";
import type { ApiResponse } from "@/lib/types";

const { data } = await api.get<ApiResponse<Announcement[]>>(ADMIN_ENDPOINTS.ANNOUNCEMENTS);
const rows = data.data;   // typed Announcement[]
```
Static paths are string constants; paths with an `:id` are **functions** returning the string (see `TENANT`, `INVOICE`, etc.).

---

## 4. Auth Model

The admin console authenticates against the same backend but with a **dedicated JWT audience: `nexton.admin`**. Login happens on `admin.nexton.work` — a reserved host that mints an `nexton.admin`-audience token (per backend tenant-resolution rules). This token is separate from tenant-audience tokens; it is what grants access to the `/admin/*` endpoints.

**Token storage (`src/lib/api.ts`).** Two layers:
- **In-memory** `currentAccessToken` — primary, cleared on reload.
- **Cookies** `nexton_admin_access_token` and `nexton_admin_refresh_token` (keys in `src/lib/constants.ts`), set with `sameSite: "Lax"`, `path: "/"`.

These cookies are **not** `httpOnly` — they are written by client JS via `js-cookie` so the app can read them back after reload. That is a deliberate trade-off: this is a pure client-rendered SPA-style admin panel with **client-side-only route protection** (there is no Next.js middleware or server-side session check).

**Route protection** lives entirely in `src/app/(dashboard)/layout.tsx`:
```ts
const { user, loading } = useAuth();
useEffect(() => { if (!loading && !user) router.push("/login"); }, [user, loading, router]);
if (loading) return <Spin/>;
if (!user) return null;
```
So every page under `(dashboard)/` is gated by this one layout. The `(auth)/` group has a pass-through layout and stays public.

**`useAuth` hook (`src/hooks/useAuth.ts`)** is the single source of auth truth:
- `login(email, password)` → POST `/auth/login`, store tokens, then GET `/auth/me`, then **verify the user holds an admin role** (`ADMIN_ROLES = superadmin | admin | support | billing` from `constants.ts`); if not, clear tokens and throw `ACCESS_DENIED`.
- `fetchUser()` (auto on mount) → if a session exists, GET `/auth/me` and re-check the admin role; a non-admin is logged out.
- `logout()` → clear tokens + redirect to `/login`.
- Exposes `{ user, loading, login, logout }`. `user.roles` drives per-role UI (e.g. the Platform Users nav item shows only for `superadmin`).

---

## 5. The i18n System

Two languages: **Lao (`lo`)** and **English (`en`)**. The system is a small React context — no external i18n library.

**How it fits together (`src/i18n/context.tsx`):**
- `I18nProvider` holds the current `locale` (defaults to `"en"`, persisted in `localStorage` under `nexton_admin_locale`).
- It exposes `t` — the **entire translation object for the active locale** — plus `locale` and `setLocale`.
- `useI18n()` returns `{ locale, t, setLocale }`.

**`t.*` accessor.** You read strings as nested properties, not lookup calls:
```ts
const { t } = useI18n();
<Button>{t.common.save}</Button>
<Menu items={[{ label: t.nav.companies }]} />
```

**Type safety enforces both files.** `src/i18n/lo.ts` is the **source of truth for the shape**: it exports the `lo` object and derives `TranslationKeys` from it (`type TranslationKeys = DeepStringShape<typeof lo>`). `src/i18n/en.ts` is declared `const en: TranslationKeys`, so it **must** match Lao's shape exactly. If the two ever diverge, TypeScript fails the build.

**LanguageSwitch (`src/components/LanguageSwitch.tsx`)** is a dropdown (globe icon) that calls `setLocale("lo" | "en")`. It sits in the dashboard header.

**RULE: always edit BOTH `en.ts` and `lo.ts`.** Adding a string to only one file breaks the type check (missing key) or leaves an untranslated key. Add it to `lo.ts` first (defines the shape) then `en.ts`:
```ts
// src/i18n/lo.ts
nav: { ..., audit: "ບັນທຶກການກວດສອບ" },
// src/i18n/en.ts
nav: { ..., audit: "Audit Log" },
// usage
<Menu.Item>{t.nav.audit}</Menu.Item>
```

---

## 6. Theming

All visual styling flows from AntD's theme, defined once in `src/theme/themeConfig.ts` and applied in `src/app/providers.tsx`:
```tsx
<ConfigProvider theme={theme}><App>{children}</App></ConfigProvider>
```

The admin panel's identity color is **indigo `#6366F1`** (chosen to distinguish the admin console from the company/tenant panels). `themeConfig.ts` sets global tokens (`colorPrimary`, text/bg/border colors, `fontFamily` including `Noto Sans Lao`, `borderRadius`, `controlHeight: 40`, status colors) and per-component overrides (dark `#111827` sider, `Menu`, `Button`, `Card`, `Table`, `Input`).

**RULE: use theme tokens, not inline hex.** When a component needs a themed value, read it from the token system rather than retyping a hex code. `SlugBadge.tsx` is the pattern to copy:
```tsx
const { token } = theme.useToken();
<code style={{ background: token.colorFillTertiary }} />
```
Retyping `#6366F1` inline (as a few older spots like the header avatar do) is legacy — prefer `token.colorPrimary`. Keeping color in the theme means one place changes the whole app.

---

## 7. Error Handling

Three layers, each for a different failure mode:

**1. Render crashes → `ErrorBoundary` (`src/components/ErrorBoundary.tsx`).** A class-based React error boundary that catches render-time exceptions, logs them to the console, and shows a localized AntD `Alert` with a Reload button. It **wraps the entire dashboard content tree** — in `(dashboard)/layout.tsx` the `<Content>` renders `<ErrorBoundary>{children}</ErrorBoundary>`. So a thrown error in any dashboard page degrades to a card instead of a white screen.

**2. Form validation errors (backend 422) → `applyApiErrorToForm` (`src/lib/apiError.ts`).** The backend returns `422 VALIDATION_ERROR` with `error.details = { field: [messages] }`. This helper maps those directly onto AntD form fields:
```ts
try {
  await api.post(ENDPOINT, values);
} catch (err) {
  if (!applyApiErrorToForm(err, form)) {   // returns true if field errors were applied
    message.error(getApiErrorMessage(err, t.common.error));
  }
}
```
It returns `true` when it attached per-field errors (form shows them inline), and `false` otherwise — in which case you fall back to a toast.

**3. General errors → `getApiErrorMessage` (`src/lib/apiError.ts`).** Extracts the best human message from an error: backend `error.message` first, then the axios/JS message, then your fallback string. Use it for toasts/notifications on any non-field failure.

---

## 8. Shared Building Blocks

Reuse these instead of re-rolling them:

| Piece | File | What it does |
|---|---|---|
| `SlugBadge` | `components/SlugBadge.tsx` | Renders a slug/code in a monospace themed pill (`token.colorFillTertiary`). Use for tenant slugs, keys, etc. |
| `SearchInput` | `components/SearchInput.tsx` | Controlled search box with search-icon prefix, `allowClear`, `maxWidth: 320`. Props: `value`, `onChange`, `placeholder`. |
| `useFormSubmittable` | `lib/useFormSubmittable.ts` | Returns `true` only when the AntD form silently passes validation — gate the submit button with it so it stays disabled until the form is valid. Pass `{ initiallyEnabled: true }` for pre-filled edit modals so the button doesn't flash disabled. |
| `defaultPagination` | `lib/pagination.ts` | AntD table pagination config (`pageSize: DEFAULT_TABLE_PAGE_SIZE = 10`, size changer, localized "Total: N"). Spread into a `<Table pagination={...}>`. |
| `slugify` | `lib/format.ts` | Lowercases, trims, strips non-word chars, collapses whitespace to `-` or `_`. |
| `formatPrice` | `lib/format.ts` | `Intl.NumberFormat` currency formatting, default `LAK`. **Money is BIGINT in the smallest currency unit** (LAK has no minor units, so the integer is the whole amount — no divide-by-100). |
| `fieldRequired` | `lib/format.ts` | Builds a localized "{field} is required" message from `t.common.fieldRequired`. |

Example submit gating:
```tsx
const submittable = useFormSubmittable(form);
<Button type="primary" htmlType="submit" disabled={!submittable}>{t.common.save}</Button>
```

---

## 9. Conventions Checklist — Adding a Feature Page

When you build a new page under `src/app/(dashboard)/<feature>/page.tsx`, follow this list:

- [ ] **Typed endpoints.** Add every backend URL to `src/lib/endpoints.ts` (static → constant, param → function). Never inline URL strings. Never include `/api/v1` (it's in the axios baseURL).
- [ ] **Typed responses.** Call via the shared `api` client and type payloads with `ApiResponse<T>` from `lib/types.ts`; remember the payload is `data.data`.
- [ ] **i18n in BOTH files.** Every user-visible string comes from `t.*`. Add the key to **both** `lo.ts` and `en.ts` (Lao defines the shape; TS enforces parity). No hardcoded English/Lao text in JSX.
- [ ] **Theme tokens, not inline hex.** Style from the AntD theme / `theme.useToken()`; do not paste `#6366F1` inline.
- [ ] **Accessible icon buttons.** Any icon-only button/action needs an `aria-label` (and/or a `title`) so it is not an unlabeled control.
- [ ] **Robust async calls.** Wrap every `api.*` call in `try/catch`. On failure use `applyApiErrorToForm(err, form)` for forms (422 field errors) and fall back to `getApiErrorMessage(err, t.common.error)` in a toast for everything else.
- [ ] **Forms.** Gate the submit button with `useFormSubmittable(form)`; use `fieldRequired`/AntD rules for validation.
- [ ] **Tables.** Spread `defaultPagination(t)` into `<Table>`; use `SearchInput` for filtering and `SlugBadge` for codes/slugs.
- [ ] **Money.** Render amounts with `formatPrice`; treat stored values as BIGINT smallest-unit LAK.
- [ ] **Auth/role gating.** Read `useAuth()` for the current user; hide role-restricted nav/actions by checking `user.roles` (e.g. `superadmin` for platform-user management), mirroring `(dashboard)/layout.tsx`.
- [ ] **`"use client"`** at the top of any interactive page/component (hooks, state, AntD).

---

Sources read: `src/lib/api.ts`, `src/lib/apiError.ts`, `src/lib/constants.ts`, `src/lib/endpoints.ts`, `src/lib/format.ts`, `src/lib/pagination.ts`, `src/lib/useFormSubmittable.ts`, `src/lib/types.ts`, `src/i18n/context.tsx` + `en.ts` + `lo.ts`, `src/components/{LanguageSwitch,SlugBadge,SearchInput,ErrorBoundary}.tsx`, `src/theme/themeConfig.ts`, `src/app/(dashboard)/layout.tsx`, `src/app/(auth)/layout.tsx`, `src/app/providers.tsx`, `src/hooks/useAuth.ts`, `package.json`, `.env.example`, and `Nexton-Backend/Makefile` (deploy note).

Note on one prompt detail: there is **no `make deploy-admin`** target in the backend repo — the admin console deploys independently via its own GitHub Actions CD to `admin.nexton.work` behind nginx. I documented it accurately rather than as stated.
