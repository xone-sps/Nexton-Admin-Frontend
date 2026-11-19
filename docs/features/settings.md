# Settings & Change Password (Super-Admin)

## Overview

The Settings page is where a signed-in super-admin sees their own account details and manages a few personal / platform preferences. It shows the profile (email, full name, roles), lets the admin **change their own password**, manage platform **bank accounts** (only for `superadmin`/`admin` roles), and switch the UI **language** between Lao and English.

The most important action is **Change Password**. The admin types their current password plus a new one (with confirmation), and on success the app shows a toast and then logs them out after ~1.5s so they sign back in with the new password.

## Screens & routes

| Route | What the user sees |
|-------|--------------------|
| `/settings` | A single page with four stacked `Card`s: **Profile** (read-only email/name/roles), **Change Password** (a 3-field form), **Bank Accounts** (managed by `BankAccountsManager`, editable only for admin roles), and **Language** (two toggle buttons: ລາວ / English). |

The page component is `src/app/(dashboard)/settings/page.tsx` and renders under the dashboard layout (sidebar + header).

## Key files

| File | Responsibility |
|------|----------------|
| `src/app/(dashboard)/settings/page.tsx` | The whole Settings screen: profile card, change-password form, bank card, language toggle. |
| `src/lib/useFormSubmittable.ts` | Reusable hook that watches a form and returns `true` only when it passes silent validation. Used to enable/disable the submit button. |
| `src/lib/endpoints.ts` | `AUTH_ENDPOINTS.CHANGE_PASSWORD` = `/auth/change-password` and other endpoint path constants. |
| `src/lib/api.ts` | Axios client (`baseURL` = `${API}/api/v1`), attaches the admin Bearer token, auto-refreshes on 401. |
| `src/lib/apiError.ts` | `applyApiErrorToForm` (maps backend `VALIDATION_ERROR.details` onto form fields) and `getApiErrorMessage` (extracts a message for a toast). |
| `src/i18n/en.ts` / `src/i18n/lo.ts` | UI strings under the `settings` key. |
| `src/theme/themeConfig.ts` | Ant Design theme tokens; `colorPrimary` = indigo `#6366F1`. |
| `internal/server/server.go` (~L535) | Registers `PUT /change-password` under the auth group; binds/validates, then branches by tenant. |
| `internal/platform/auth/platform.go` (`PlatformChangePassword`) | Backend logic for platform staff: verifies current password, hashes and stores the new one in `platform_users`. |

Note: a super-admin token has an empty `TenantID`, so the handler calls `PlatformChangePassword` (updates `platform_users`), not the tenant `ChangePassword`.

## Data flow

```
[Change Password form]           src/app/(dashboard)/settings/page.tsx
        | onFinish(values)
        v
  api.put(AUTH_ENDPOINTS.CHANGE_PASSWORD, {          src/lib/api.ts (axios)
        current_password, new_password })            adds Bearer token
        |
        v  PUT /api/v1/auth/change-password
  server.go handler  --------> claims.TenantID == "" ?
        |                          -> PlatformChangePassword()   internal/platform/auth/platform.go
        v                                |
   control DB: platform_users  <---------+  (verify current hash, write new hash)
        |
        v  { success: true, data: { message } }
   back to UI: toast success -> form.resetFields() -> logout() after 1.5s
```

The form only sends `current_password` and `new_password` (the `confirm_password` field is client-side only). The interceptor in `src/lib/api.ts` adds the `Authorization: Bearer` header automatically. Because the super-admin JWT carries no tenant, the backend routes the change to the `platform_users` table in the control DB, not any tenant DB.

## API contract

| Method | Path | Purpose |
|--------|------|---------|
| PUT | `/api/v1/auth/change-password` | Change the signed-in user's own password. Body: `{ "current_password": string, "new_password": string }`. Auth: Bearer token required (admin or tenant audience). |

Standard envelope `{ success, data, error, meta }`:
- **Success (200):** `{ "success": true, "data": { "message": "Password changed successfully" } }`.
- **Wrong current password (400):** `error.code = "PASSWORD_MISMATCH"`.
- **Invalid body (422):** `error.code = "VALIDATION_ERROR"` with `error.details` per field (e.g. `new_password` fails the backend `strongpassword` rule). `applyApiErrorToForm` maps these `details` onto the matching form fields.
- **Bind failure (400):** `error.code = "INVALID_REQUEST"`.

## i18n

All strings for this screen live under the top-level **`settings`** key in `src/i18n/en.ts` and `src/i18n/lo.ts` (e.g. `settings.changePassword`, `settings.currentPassword`, `settings.newPassword`, `settings.confirmPassword`, `settings.passwordChanged`, `settings.passwordChangeError`, `settings.passwordMismatch`). Validation messages like `t.validation.required` and `t.validation.passwordMin` live under the `validation` key.

To add or change a label: edit **both** `en.ts` and `lo.ts` (keep the key spelling identical in both), then use it in the component as `t.settings.<key>`. If a key exists in only one file, TypeScript typing will break — always add to both.

## Customize it

All edits below are in `src/app/(dashboard)/settings/page.tsx` unless noted.

- **Change a visible label:** don't hardcode text. Add/edit the key under `settings` in both `src/i18n/en.ts` and `src/i18n/lo.ts`, then reference `t.settings.<key>` in the JSX (see the `<Card title>` and `<Form.Item label>` usages).

- **Change/add form validation:** each field is a `<Form.Item rules={[...]}>`. The password-strength check is the local `isStrongPassword` helper (currently just `value.length >= 8`) wired into the `new_password` validator around lines 155–163 — edit that function to change the rule, and update `t.validation.passwordMin` text. The confirm-match rule is the `validator` on `confirm_password` (lines 171–181). Remember the **backend** also enforces `strongpassword` on `new_password`; if you loosen the frontend, the API can still reject with `VALIDATION_ERROR`.

- **The submit-button gating pattern (reused elsewhere):** the button is `disabled={!ok}` where `const ok = useFormSubmittable(form)`. The hook (`src/lib/useFormSubmittable.ts`) uses `Form.useWatch` + `form.validateFields({ validateOnly: true })` so the button enables only when all rules pass, without showing errors early. For an **edit drawer that opens pre-filled with valid data**, call `useFormSubmittable(form, { initiallyEnabled: true })` so the button doesn't flash disabled on first render. Reuse this hook on any new form instead of tracking validity by hand.

- **Add an action button (with accessibility):** put a `<Button>` inside a `<Space>` in the relevant card. For icon-only buttons, always add an `aria-label` and wrap in a `<Tooltip title={...}>` so screen readers and hover users both get the label, e.g. `<Tooltip title={t.settings.x}><Button aria-label={t.settings.x} icon={<KeyOutlined />} /></Tooltip>`.

- **Restyle using the theme token (not inline hex):** the indigo brand color `#6366F1` is defined once as `colorPrimary` in `src/theme/themeConfig.ts`. Use `type="primary"` on buttons (as the language toggle does) so they inherit the token — do **not** write `style={{ color: "#6366F1" }}`. To rebrand, change the token in `themeConfig.ts`.

- **Add a field to the password form:** add a new `<Form.Item name="...">`, include it in the `ChangePasswordForm` type (lines 31–35), and add it to the `api.put(...)` body (lines 58–61). If the backend must receive it, also add the field to `ChangePasswordRequest` in `internal/platform/auth/service.go`.

- **Bank accounts / table columns, search, filter, pagination:** those live in the separate `src/components/BankAccountsManager` component (rendered at line 200), not in this page. Add columns/filters/page-size there. This Settings page itself has no data table or pagination.

## Gotchas

- **Auto-logout after success:** on success the code calls `logout()` after a 1.5s `setTimeout` (line 65). This is intentional (re-authenticate with the new password) but means the success toast is short-lived and the user leaves the page. Don't remove the toast delay without adjusting this.
- **Only two fields hit the API:** `confirm_password` is validated client-side only and never sent. The match check is purely frontend.
- **Backend routes by tenant, not by role:** the handler picks `PlatformChangePassword` vs `ChangePassword` based on whether `claims.TenantID` is empty (server.go ~L551). Super-admin tokens have no tenant, so they always write to `platform_users`. Don't assume role decides this.
- **Wrong current password returns 400 `PASSWORD_MISMATCH`, not 401.** `applyApiErrorToForm` only maps `VALIDATION_ERROR`, so a `PASSWORD_MISMATCH` falls through to `message.error(getApiErrorMessage(...))` — it shows as a toast, not an inline field error.
- **Frontend and backend password rules can drift.** Frontend requires length ≥ 8; backend uses its `strongpassword` validator. If they differ, a password can pass the button gate but still be rejected by the API (surfaces as a toast via the 422 path).
- **Bank card visibility:** `BankAccountsManager` is always rendered, but `canEdit` is `true` only when `user.roles` includes `superadmin` or `admin` (lines 49–51). Non-admin roles see it read-only.
- **No `user` = blank page:** the component returns `null` if `useAuth()` has no user (line 53), so nothing renders until auth loads.
