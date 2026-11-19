# Bank Accounts

## Overview

Bank Accounts lets a super-admin manage the platform's own bank accounts — the accounts that tenants transfer money to when they pay their invoices. The admin adds one or more accounts (bank name, account name, account number, branch), and marks exactly one as the **default**. The default account is the one printed on invoice PDFs, so tenants know where to pay.

It is a simple CRUD screen plus a "set default" action. Only users with the `superadmin` or `admin` role can edit; everyone else sees the list read-only.

## Screens & routes

- **Route:** `/settings` — file `src/app/(dashboard)/settings/page.tsx` (Next.js App Router, inside the `(dashboard)` route group).
- The Bank Accounts feature is **not its own page**. It is one `Card` on the Settings page (titled with a `BankOutlined` icon + `t.bank.title`), rendered as `<BankAccountsManager canEdit={canEditBank} />`.
- What the user sees: a subtitle line, an "Add account" button (only when `canEdit`), and a table of accounts. Each row shows bank name (with a gold **Default** tag and/or **Inactive** tag), account name, account number (monospace), branch, and — when `canEdit` — action buttons: set-default (star), edit (pencil), delete (trash). Add/Edit open a modal form.

## Key files

| File | Responsibility |
|------|----------------|
| `src/components/BankAccountsManager.tsx` | The whole feature UI: table, add/edit modal, set-default, delete, data fetch. |
| `src/app/(dashboard)/settings/page.tsx` | Mounts `BankAccountsManager` in a Card; computes `canEditBank` from user roles. |
| `src/lib/endpoints.ts` | `ADMIN_ENDPOINTS.BANK_ACCOUNTS`, `BANK_ACCOUNT(id)`, `BANK_ACCOUNT_DEFAULT(id)` path constants. |
| `src/lib/api.ts` | Axios client (base `${API}/api/v1`), attaches Bearer token, auto-refreshes on 401. |
| `src/lib/types.ts` | `BankAccount` and `ApiResponse<T>` types. |
| `src/i18n/en.ts` / `src/i18n/lo.ts` | The `bank` string block (labels, messages). |
| `src/theme/themeConfig.ts` | Ant Design theme tokens (indigo `#6366F1` primary). |
| `internal/platform/admin/bank_accounts.go` (backend) | Go control-plane handler + service + repository for all 5 endpoints; also `GetDefaultBankAccount` used by the invoice PDF generator. |

## Data flow

```
User clicks (Add / Edit / Set default / Delete)
        │
        ▼
BankAccountsManager.tsx  ──►  api (axios, src/lib/api.ts)
        │                       adds Bearer token
        │                       POST/PUT/DELETE  /api/v1/admin/bank-accounts...
        ▼
Backend Handler (bank_accounts.go)
        │  Service (business rules) ──► Repository (SQL)
        ▼
Control DB  ── table: bank_accounts
        │
        ▼
{ success, data, ... }  ──►  back to component  ──►  message.success(...) + fetchAccounts() re-loads the table
```

Every mutating action calls the API, shows a success/error toast, then calls `fetchAccounts()` which does `GET /admin/bank-accounts` and refills the table. The `SetDefaultBankAccount` SQL runs in a transaction that clears the old default and sets the new one, so there is always exactly one default. The invoice PDF generator reads the default via the backend's `GetDefaultBankAccount` (default **and** active).

## API contract

All paths are under the axios base `/api/v1`. All responses use the standard envelope `{ success, data, error, meta }`; the component reads `data.data`.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/admin/bank-accounts` | List all accounts (default first, then newest). Returns `data: BankAccount[]`. |
| POST | `/admin/bank-accounts` | Create an account. Body: `bank_name`, `account_name`, `account_number`, `branch`, `is_default`. First account (or `is_default: true`) becomes default. |
| PUT | `/admin/bank-accounts/:id` | Partial update. Body: `bank_name`, `account_name`, `account_number`, `branch`, `is_active`. |
| DELETE | `/admin/bank-accounts/:id` | Delete. If it was default, the newest remaining account is promoted to default. |
| POST | `/admin/bank-accounts/:id/set-default` | Make this account the default (also forces `is_active = true`). Empty body `{}`. |

`BankAccount` fields (from the Go `BankAccountResponse`): `id`, `bank_name`, `account_name`, `account_number`, `branch`, `is_default`, `is_active`, `created_at`. Backend validation: `bank_name`/`account_name` required max 200, `account_number` required max 100, `branch` optional max 200.

Note the asymmetry: `is_default` can only be set on **create** or via **set-default** — the update (PUT) path does not accept `is_default`. And `is_active` can only be changed on **update**, not on create (create always inserts `is_active = true`).

## i18n

All strings live under the top-level **`bank`** key in both `src/i18n/en.ts` (around line 289) and `src/i18n/lo.ts` (around line 287). Keys include `title`, `subtitle`, `bankName`, `accountName`, `accountNumber`, `branch`, `addAccount`, `editAccount`, `setDefault`, `default`, `active`, `inactive`, `makeDefault`, `added`, `updated`, `deleted`, `defaultSet`, `deleteConfirm`, `noAccounts`. Some shared labels come from other blocks: `t.common.*` (edit/delete/save/create/cancel/actions/error) and `t.validation.required`.

To add or change a label: edit the `bank` block in **both** `en.ts` and `lo.ts` (they must have matching keys), then use it in the component as `t.bank.yourKey`. If you add a key to only one file, the Lao (or English) side will be `undefined`.

## Customize it

All edits below are in `src/components/BankAccountsManager.tsx` unless noted.

- **Change a label** — edit the `bank` block in `src/i18n/en.ts` and `src/i18n/lo.ts` (both). Do not hardcode text in the component.

- **Add a table column** — add an entry to the `columns: ColumnsType<BankAccount>` array (starts ~line 151). Example: a "Created" column: `{ title: t.bank.created, dataIndex: "created_at", key: "created_at", render: (v: string) => new Date(v).toLocaleDateString() }`. Add the `created` label to both i18n files. The field must exist on `BankAccount` (it does for `created_at`).

- **Add a field to the create/edit modal** — add a `<Form.Item>` inside the `<Form>` (~lines 257-289), add the field to the `FormValues` type (~line 34), include it in the `api.post`/`api.put` body in `handleSubmit` (~lines 94-109), and set it in `openEdit` (~line 80) so edit pre-fills. Remember the backend must accept the new field — check `CreateBankAccountRequest` / `UpdateBankAccountRequest` in `internal/platform/admin/bank_accounts.go`; adding a field the backend ignores does nothing.

- **Change / add form validation** — edit the `rules` on the relevant `<Form.Item>`. E.g. limit account number length: `rules={[{ required: true, message: t.validation.required }, { max: 100, message: t.validation.tooLong }]}`. Keep it consistent with backend `validate` tags (max 200 / 100). Cross-field validators use the `({ getFieldValue }) => ({ validator })` shape (see the password-confirm example in `settings/page.tsx`).

- **Add a search or filter** — the list is small and loaded fully client-side, so filter in memory. Add a `const [query, setQuery] = useState("")`, an `<Input.Search>` above the `<Table>`, and pass a filtered array to `dataSource` (e.g. `accounts.filter(a => a.bank_name.toLowerCase().includes(query.toLowerCase()))`). No backend change needed.

- **Add an action button** — add another `<Tooltip title={t.bank.something}><Button type="link" size="small" icon={<SomeIcon />} onClick={...} aria-label={t.bank.something} /></Tooltip>` inside the actions column `<Space>` (~lines 183-210). Import the icon from `@ant-design/icons`. Always give a `Tooltip` and an `aria-label` for accessibility (the icon-only buttons here rely on the tooltip title; add explicit `aria-label` too).

- **Restyle with the theme token instead of inline hex** — the code uses `style={{ fontWeight: 500 }}` and `fontFamily: "monospace"` inline; the gold Default tag uses `color="gold"`. Prefer AntD tokens/props over raw hex. For any custom color use the indigo primary `#6366F1` via the theme in `src/theme/themeConfig.ts` (`colorPrimary`) or AntD `type="primary"`, rather than pasting the hex in JSX.

- **Change page size / pagination** — the `<Table>` currently sets `pagination={false}` (~line 240) and shows all rows. To paginate, set `pagination={{ pageSize: 10 }}`. Because the list is loaded fully client-side, this paginates in the browser only.

## Gotchas

- **Permissions are client-side only.** `canEdit` comes from `canEditBank` in `settings/page.tsx` (`role === "superadmin" || "admin"`). When `false`, the component hides the Add button and the whole actions column — but the real gate is the backend admin auth on `/admin/*`. Do not treat the hidden buttons as security.

- **Full list, no server pagination.** `fetchAccounts` calls `GET /admin/bank-accounts` with no page params and the backend returns every account in one array (ordered default-first, then newest). There is no `per_page`; this is fine because the account list is tiny, but any filtering/pagination you add is client-side.

- **Exactly one default, enforced server-side.** Set-default runs in a DB transaction (clear old default, set new). Deleting the default promotes the newest remaining account. You cannot unset the default directly from the UI — you can only move it to another account.

- **Set-default force-activates.** `SetDefaultBankAccount` also sets `is_active = true`. So making an inactive account the default silently re-activates it.

- **Invoice PDF uses default AND active.** The PDF reads `GetDefaultBankAccount` which requires `is_default = true AND is_active = true`. Normally the default is always active (set-default forces it), but if data is edited out-of-band to deactivate the default, invoices could end up with no bank account — nothing in the UI warns about this.

- **`is_default` is create/set-default only; `is_active` is update-only.** The edit modal cannot change the default (use the star button) and the create modal cannot set active/inactive (new accounts are always active). This split matches the backend request structs.

- **Errors are swallowed on load.** `fetchAccounts` has an empty `catch {}` — if the list request fails, the table just shows empty with no error toast. Mutations (create/update/delete/set-default) do show errors via `getApiErrorMessage`.

- **`saved` i18n key is unused.** `t.bank.saved` exists in both i18n files but the component uses `added`/`updated` instead; leave it or clean it up, but don't rely on it firing.
