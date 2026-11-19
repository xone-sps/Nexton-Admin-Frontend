# Platform Users (Staff & RBAC)

## Overview
Platform Users are the internal staff who can log into the Nexton super-admin console (`admin.nexton.work`). They are **completely separate** from tenant users — they live in the control-plane `platform_users` table, not in any tenant database. A super-admin uses this screen to add new staff, give each one a role (Super Admin, Admin, Support, Billing), reset their password, activate/deactivate them, and remove staff who leave.

Only a user whose own role is `superadmin` can open this page at all — everyone else sees a 403 screen. Deletes are **soft-deletes** (the row stays with `deleted_at` set), you cannot delete your own account, and the backend refuses to remove or demote the last active super-admin so the console can never be locked out.

## Screens & routes
- **Route:** `/platform-users` — file `src/app/(dashboard)/platform-users/page.tsx`.
- **What the user sees:** a page title + subtitle, a Refresh button, a "New User" button, a search box, and a table of staff (Name, Email, Role tag, Status tag, Last login, row actions Edit/Delete). Creating or editing opens a right-side **Drawer** with the form. Non-superadmins get an Ant Design `Result status="403"` instead of the table.

## Key files
| File | Responsibility |
|------|----------------|
| `src/app/(dashboard)/platform-users/page.tsx` | The whole feature UI: table, search, create/edit drawer, delete confirm, role gate |
| `src/lib/endpoints.ts` | `PLATFORM_USER_ENDPOINTS` — the API paths |
| `src/lib/api.ts` | Axios client (base `${API}/api/v1`, bearer token, auto-refresh on 401) |
| `src/lib/types.ts` | `PlatformUser` and `PlatformRole` TypeScript types |
| `src/i18n/en.ts` / `src/i18n/lo.ts` | `platformUsers` label strings (incl. `roles` and `roleHints`) |
| `src/lib/pagination.ts` | `defaultPagination(t)` — table page size + total display |
| `internal/platform/admin/platformusers_handler.go` | Echo route handlers (list/get/create/update/delete) |
| `internal/platform/admin/platformusers_service.go` | Business rules: email uniqueness, last-superadmin guard, no self-delete |
| `internal/platform/admin/platformusers_repository.go` | SQL against `platform_users` (soft-delete, search, pagination) |

## Data flow
```
[User clicks "New User" / Save / Delete in page.tsx]
        |
        v
 api.get/post/put/delete  (src/lib/api.ts, axios + Bearer token)
        |
        v
 PLATFORM_USER_ENDPOINTS  ->  /api/v1/admin/platform-users[/:id]
        |
        v
 platformusers_handler.go  ->  service.go (rules)  ->  repository.go
        |
        v
   control DB: platform_users table
        |
        v
 { success, data, error, meta }  <-- back up the same chain --> setUsers(...) re-renders table
```
The page keeps the staff list in React state (`users`) and re-fetches with `fetchUsers()` after every create/update/delete. The service layer enforces the invariants (unique email, cannot delete self, cannot remove the last active superadmin) and returns typed errors that the handler maps to HTTP status codes. Passwords are hashed (`auth.HashPassword`) in the service before they ever reach the DB.

## API contract
Base path is prefixed with `/api/v1`. All responses use the standard envelope `{ success, data, error, meta }`; the list route also fills `meta` with `{ page, per_page, total, total_pages }`.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/v1/admin/platform-users` | List staff. Query params: `page`, `per_page`, `role`, `search`. Returns `data: PlatformUser[]` + `meta` |
| POST | `/api/v1/admin/platform-users` | Create staff. Body: `email`, `password`, `first_name`, `last_name`, `role`. 409 `EMAIL_TAKEN` on duplicate |
| GET | `/api/v1/admin/platform-users/:id` | Get one staff member |
| PUT | `/api/v1/admin/platform-users/:id` | Partial update: `first_name`, `last_name`, `role`, `is_active`, optional `password`. Email is NOT editable. 409 `LAST_SUPERADMIN` if it would remove the last super-admin |
| DELETE | `/api/v1/admin/platform-users/:id` | Soft-delete. 409 `CANNOT_DELETE_SELF`, 409 `LAST_SUPERADMIN` |

Notes: the create form sends `password` as required; the edit form omits `password` unless the user types a new one (`if (values.password) payload.password = ...`). The frontend endpoint constants are `PLATFORM_USER_ENDPOINTS.LIST` and `PLATFORM_USER_ENDPOINTS.ONE(id)` in `src/lib/endpoints.ts`.

## i18n
All labels live under the top-level key **`platformUsers`** in both `src/i18n/en.ts` (around line 249) and `src/i18n/lo.ts` (around line 247). This object also holds two nested maps: `roles` (display names of the 4 roles) and `roleHints` (the small grey description shown next to each role in the select dropdown).

To add or change a label you must edit **both** files with the same key, e.g. add `platformUsers.exportBtn: "Export"` in `en.ts` and `platformUsers.exportBtn: "..."` (Lao) in `lo.ts`, then read it in the page as `t.platformUsers.exportBtn`. If you add a key to only one file the types (`TranslationKeys`) will not match and the build will fail.

## Customize it

**Add a table column.** Edit the `columns` array in `page.tsx` (starts ~line 192). Add an object like `{ title: t.platformUsers.createdAt, dataIndex: "created_at", key: "created_at", render: (v) => new Date(v).toLocaleDateString() }`. `created_at` is already returned by the API and typed on `PlatformUser` (`src/lib/types.ts`). Add the `createdAt` label to both i18n files.

**Change a label.** Edit the string under `platformUsers` in `en.ts` AND `lo.ts` (see i18n section). Do not hardcode text in `page.tsx` — always go through `t.platformUsers.*`.

**Change / add form validation.** Rules live inline on each `<Form.Item rules={[...]}>` in the drawer (~lines 347–406). Example: enforce a minimum password length by adding `{ min: 8, message: t.validation.passwordMin }` to the `password` item's rules. Required-field messages use the `fieldRequired(t, label)` helper from `src/lib/format`. Note the password item already switches rules on `editing` (required on create, optional on edit).

**Add a search or filter.** Search already exists: the `SearchInput` (~line 300) updates `search` state, and `fetchUsers` passes it as the `search` query param. To add a **role filter**, add a `<Select>` next to the search box, store its value in state (e.g. `roleFilter`), and pass it in the `params` of the `api.get` call in `fetchUsers` (~line 79) as `role: roleFilter || undefined`. The backend already supports `role` filtering (`platformusers_repository.go` line 26).

**Add an action button.** In the `actions` column render (~line 242), add another `<Tooltip title={...}><Button ... /></Tooltip>` inside the `<Space>`. Give the icon button a meaningful `aria-label` (e.g. `aria-label={t.platformUsers.resetPassword}`) and wrap it in a `Tooltip` like the existing Edit/Delete buttons. Follow the existing pattern of disabling the button for special cases (the Delete button is `disabled={isSelf}` where `isSelf = r.id === user?.user_id`).

**Restyle with the theme token.** The primary colour is defined once as `colorPrimary: "#6366F1"` (indigo) in `src/theme/themeConfig.ts`. Ant Design `type="primary"` buttons and tags already pick this up — do NOT paste `#6366F1` inline. If you need the colour in custom CSS/style, read it from the theme via `theme.useToken()` rather than a hardcoded hex.

**Change page size / pagination.** The table uses `pagination={defaultPagination(t)}` (`src/lib/pagination.ts`), whose page size comes from `DEFAULT_TABLE_PAGE_SIZE` in `src/lib/constants.ts`. Change that constant to affect all admin tables, or pass a custom object to the `<Table pagination={...}>` prop for this page only. **Important:** see Gotchas — this table paginates on the client, not the server.

**Add a new field to the create/edit drawer.** (1) Add the field to `FormValues` (~line 49) and to `PlatformUser` in `src/lib/types.ts`. (2) Add a `<Form.Item name="yourField">` in the drawer form. (3) Include it in the `payload` in `handleSubmit` (~lines 117 & 127). (4) Add matching backend support in `platformusers_service.go` / `platformusers_repository.go` (request struct, SQL column) — the frontend field will be silently dropped otherwise.

## Gotchas
- **Access is superadmin-only, client-side.** The page checks `user?.roles?.includes("superadmin")` and shows a 403 result, but this is only a UI gate. The real enforcement must be on the backend admin routes — do not rely on the frontend check for security.
- **The list is fetched fully client-side.** `fetchUsers` requests `per_page: 100` and the table paginates that in-memory (`defaultPagination`). The API supports real server pagination (`page`/`per_page` + `meta`), but this page ignores `meta` and never pages the server. With more than 100 staff, rows beyond the first 100 will not appear until you switch to server-driven pagination.
- **Search re-queries the server.** Because `fetchUsers` depends on `search` and runs in a `useEffect`, every keystroke change to `search` triggers a new API call — there is no debounce here beyond whatever `SearchInput` provides.
- **Email is immutable after create.** The email `<Input>` is `disabled` when editing, and the PUT handler/service never updates email. To rename an account you delete and recreate.
- **Self-delete is blocked in two places.** The Delete button is disabled for your own row (`isSelf`), and the backend also returns 409 `CANNOT_DELETE_SELF` (comparing `id` to the acting user id) as a safety net.
- **Last-superadmin guard.** Update and Delete both call `CountActiveSuperadmins` and return 409 `LAST_SUPERADMIN` if the action would demote, deactivate, or delete the final active super-admin. Handle this error code in the UI if you want a friendly message (currently it falls through to the generic error toast via `getApiErrorMessage`).
- **Soft-delete only.** `SoftDeletePlatformUser` sets `deleted_at` and `is_active = false`; the row is never physically removed, and all reads filter `deleted_at IS NULL`. A deleted email is considered free again for a new create.
- **`data.data || []` fallback.** The page reads `data.data` from the envelope; if the backend shape changes (e.g. wraps the list differently), the table will silently show empty rather than error.
