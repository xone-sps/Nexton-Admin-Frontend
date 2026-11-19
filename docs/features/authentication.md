# Authentication & Session

## Overview

The super-admin console is used by Nexton platform staff (not tenant/company users). A staff member signs in with email + password on the login screen. The backend checks the credentials against the `platform_users` table (a separate identity store from tenant HR users), and if the person has an allowed platform role, they land on the admin dashboard. Everything else in the console is only reachable once a valid session exists.

A "session" here is a pair of JWT tokens (access + refresh) tagged with the `nexton.admin` audience and signed with a dedicated admin signing secret. The frontend keeps these tokens in browser cookies (plus an in-memory copy of the access token) and automatically refreshes them when the access token expires, so the user is not logged out mid-work.

## Screens & routes

- `/(auth)/login` → `src/app/(auth)/login/page.tsx` — the only public screen. Shows the Nexton Admin logo, an email field, a password field, and a "Sign in" button, on an indigo gradient background with a language switcher in the top-right corner. On a failed login it shows an inline `Alert` plus a toast.
- `/(auth)/layout.tsx` — a pass-through layout (`<>{children}</>`), no chrome. It exists only to keep the login page outside the dashboard shell.
- `/(dashboard)/*` → `src/app/(dashboard)/layout.tsx` — every authenticated page (dashboard, companies, packages, billing, platform-users, settings). This layout is where client-side route protection lives: if there is no logged-in `user` after the auth check finishes, it redirects to `/login`.

## Key files

| File | Responsibility |
|------|----------------|
| `src/app/(auth)/login/page.tsx` | Login form UI, calls `login()`, shows errors |
| `src/app/(dashboard)/layout.tsx` | Dashboard shell + **client-side route guard** (redirect to `/login` when no user) |
| `src/hooks/useAuth.ts` | `login` / `logout` / `fetchUser`, role check, holds `user` state |
| `src/lib/api.ts` | Axios instance, token cookie helpers, request-auth + **401→refresh→retry** interceptor |
| `src/lib/apiError.ts` | Reads backend error envelope, maps `VALIDATION_ERROR` details onto form fields |
| `src/lib/endpoints.ts` | `AUTH_ENDPOINTS` constants (`/auth/login`, `/auth/refresh`, `/auth/me`, `/auth/change-password`) |
| `src/lib/constants.ts` | Cookie key names, `ADMIN_ROLES` allow-list, default page size |
| `src/theme/themeConfig.ts` | Ant Design theme tokens (indigo `#6366F1`) |
| `src/i18n/en.ts` / `src/i18n/lo.ts` | `auth` string block (labels, error messages) |
| `internal/server/server.go` (`~L385–535`) | Registers `/auth/login`, `/auth/refresh`, `/auth/me`; picks the audience from the host |
| `internal/platform/auth/platform.go` | `PlatformLogin`, `PlatformRefresh`, `GetPlatformUser` — the admin-audience control-plane handlers |

## Data flow

```
[Login form]  page.tsx onFinish(email, password)
     |
     v
useAuth.login()  ->  api.post("/auth/login")   (axios, src/lib/api.ts)
     |                      |
     |                      v
     |            POST /api/v1/auth/login  ->  server.go  ->  PlatformLogin()
     |                      |                                    |
     |                      |                          SELECT ... FROM platform_users   (control DB)
     |                      |                          CheckPassword (bcrypt)
     |                      |                          mint nexton.admin JWT pair
     |                      v                                    |
     |            { success, data:{access_token,        <-------+
     |              refresh_token, expires_at} }
     v
setAdminAuthTokens()  (cookies + in-memory)
     |
     v
useAuth  ->  api.get("/auth/me")  ->  GET /api/v1/auth/me  ->  GetPlatformUser()
     |                                                             |
     |                                          returns {user_id, email, roles:[role], ...}
     v
hasAdminRole(roles)?  --no-->  clear tokens, throw ACCESS_DENIED
     |
    yes -> setUser(userData) -> router.push("/")
```

Login is a two-step handshake: first `POST /auth/login` returns the token pair, which the frontend stores; then `GET /auth/me` is called to load the user and verify the role is in `ADMIN_ROLES`. If the role is not allowed, the tokens are cleared and the login is rejected with `ACCESS_DENIED` even though the credentials were valid. On every later request the axios request interceptor attaches `Authorization: Bearer <access_token>`, and if a request gets a `401`, the response interceptor uses the refresh token to get a new pair and retries the original request once.

## API contract

All responses use the standard envelope `{ success, data, error, meta }`. On error, `data` is omitted and `error` carries `{ code, message, details? }`.

| Method | Path | Purpose |
|--------|------|---------|
| POST | `/api/v1/auth/login` | Authenticate. Body `{ email, password }`. On admin host it runs `PlatformLogin`. Returns `data: { access_token, refresh_token, expires_at, must_change_password }` |
| POST | `/api/v1/auth/refresh` | Exchange a valid refresh token for a new pair. Body `{ refresh_token }`. Returns `data: { access_token, refresh_token, expires_at }` |
| GET | `/api/v1/auth/me` | Current user. Returns `data: { user_id, tenant_id, email, first_name, last_name, roles, modules, permissions, employee_id }`. For platform staff `tenant_id` is `""` and `roles` is a single-element array (`[role]`) |
| PUT | `/api/v1/auth/change-password` | Change own password (defined in `AUTH_ENDPOINTS.CHANGE_PASSWORD`, used from settings; not part of the login flow) |

Notes on the backend:
- The audience is chosen from the request Host (`loginAudience(...)` in `server.go`). For the admin console host, audience is `nexton.admin`, so login/refresh route to `PlatformLogin` / `PlatformRefresh` and read `platform_users`.
- The `nexton.admin` token is signed with a **separate admin secret** (`jwtCfg.AdminSecret` in `internal/platform/auth/service.go`), different from the tenant and portal secrets. A tenant token will not validate on admin routes and vice-versa.
- `PlatformRefresh` re-reads the platform user, so a deactivated/deleted staffer's refresh stops working immediately.

## i18n

Auth strings live under the top-level `auth` key in `src/i18n/en.ts` and `src/i18n/lo.ts` (keys: `login`, `logout`, `email`, `password`, `loginTitle`, `loginSubtitle`, `loginButton`, `loginError`, `accessDenied`). Field-validation messages live under the separate `validation` key (e.g. `validation.email`).

To add or change a label: edit the `auth` block in **both** `en.ts` and `lo.ts` (keep the keys identical in the two files, only the text differs), then read it in a component with `const { t } = useI18n();` and use `t.auth.<key>`. If you only edit one file the other language will be missing the string.

## Customize it

- **Change a label / error text** — edit the `auth` block in `src/i18n/en.ts` AND `src/i18n/lo.ts`. Example: the "Access denied" message is `auth.accessDenied`; the login page maps the thrown `ACCESS_DENIED` error to `t.auth.accessDenied` in `onFinish` (login/page.tsx).
- **Change/add form validation** — in `src/app/(auth)/login/page.tsx`, edit the `rules` arrays on the `<Form.Item>` for `email` / `password`. Reuse `fieldRequired(t, label)` and `t.validation.*` for messages so text stays translatable. To map backend field errors onto the form instead, use `applyApiErrorToForm(err, form)` from `src/lib/apiError.ts`.
- **Add a login field** (e.g. a one-time code) — add a `<Form.Item name="...">` in login/page.tsx, extend `LoginFormValues`, and pass the value through `useAuth.login(...)` and into the `api.post(AUTH_ENDPOINTS.LOGIN, {...})` body in `src/hooks/useAuth.ts`. The backend must accept the new field too.
- **Change which roles can enter the console** — edit `ADMIN_ROLES` in `src/lib/constants.ts`. This array is checked by `hasAdminRole()` in `useAuth.ts` on both login and page load. (Do not confuse it with `PLATFORM_USER_ADMIN_ROLES`, which gates only the Platform Users page.)
- **Restyle using the theme token** — the login page and Ant components read `colorPrimary` from `src/theme/themeConfig.ts` (indigo `#6366F1`). Prefer editing that token over the inline hex values currently in login/page.tsx (e.g. `background: "#6366F1"` on the submit button, the gradient, the `SafetyCertificateOutlined` color). For a global brand change, change the token; for a one-off, keep it local.
- **Change token cookie names / storage** — edit `ADMIN_ACCESS_TOKEN_KEY` / `ADMIN_REFRESH_TOKEN_KEY` in `src/lib/constants.ts`, consumed by `setAdminAuthTokens` / `getAdminAccessToken` / `clearAdminAuthTokens` in `src/lib/api.ts`. Cookie flags (`sameSite: "Lax"`, `path: "/"`) are set in `setAdminAuthTokens`.
- **Change where login redirects after success** — `router.push("/")` at the end of `login` in `useAuth.ts`; the post-logout / guard redirect target `"/login"` is in `logout` (useAuth.ts) and in the dashboard-layout guard.
- **Adjust the auto-refresh behavior** — the `401 → refresh → retry` logic is the response interceptor in `src/lib/api.ts`. It skips refresh for the login and refresh endpoints, retries only once (`originalRequest._retry`), and on refresh failure clears tokens and does `window.location.href = "/login"`.

## Gotchas

- **Route protection is client-side only.** There is no Next.js middleware. Protection is the `useEffect` guard in `src/app/(dashboard)/layout.tsx`, which redirects to `/login` after `useAuth` finishes loading with no user. This means the page briefly renders/loads on the client before redirecting, and it is not a security boundary — the real enforcement is the backend JWT check on every `/api/v1/*` call. Never rely on the client guard to hide data.
- **Tokens are in non-httpOnly cookies + memory.** `js-cookie` sets readable cookies, and the access token is also kept in the module-level `currentAccessToken`. Because the cookies are not httpOnly, they are reachable from JS (XSS exposure) — this is intentional for the SPA refresh flow but worth knowing.
- **Login is a two-request flow.** `login` calls `/auth/login` then `/auth/me`. A valid password with a non-admin role still fails, but only after the second call, and the tokens are cleared before throwing `ACCESS_DENIED`. If `/auth/me` fails for other reasons the user object is not set.
- **Admin uses a separate audience and signing secret.** `nexton.admin` tokens are minted and verified with `AdminSecret`, distinct from tenant/portal secrets. If `JWT_ADMIN_SECRET` is unset on the backend, admin login/refresh error out ("JWT admin secret not configured"). Admin login only works on the admin host, since the audience is chosen from the request Host.
- **`/auth/me` shape differs for platform staff.** `tenant_id` comes back as `""`, `roles` is a single-item array built from the one `role` column, and `modules` / `permissions` are empty. Code that assumes a tenant id or multiple roles/modules for admin users will misbehave.
- **Refresh can hard-navigate.** On a missing or rejected refresh token the interceptor does `window.location.href = "/login"` (full page reload), not a Next router push, so React state is wiped. Concurrent 401s each only retry once.
- No feature here fetches a large client-side list; pagination concerns apply to the data pages (companies, billing), not to auth.
