# Packages & Modules

## Overview

A super-admin uses this feature to define the **subscription packages** (plans) that tenant companies can buy — for example "Starter", "Professional", "Enterprise". Each package has a name, a unique key, a base price in LAK, a public/private flag, and a set of **modules** it unlocks (Core HR, Payroll, Recruitment, and so on). When a company subscribes to a package, the modules included in that package decide which parts of the product they can use.

**Modules** themselves are a fixed, read-only catalog. The super-admin cannot create or edit modules from this screen — they only pick which existing modules belong to each package. So the day-to-day work here is: create packages, adjust their price/modules, and turn them active or public.

## Screens & routes

There is one screen:

- **Route:** `/packages` (Next.js App Router file `src/app/(dashboard)/packages/page.tsx`)
- **What the user sees:** a page titled "Packages" with a **Refresh** button, a **New Package** button, a search box, and a table of packages. Each row shows the package name, its key (as a slug badge), a blue tag with the count of included modules, the base price, and an active/inactive status tag. The last column has an **Edit** button.
- Clicking **New Package** or **Edit** opens a right-side **Drawer** with a form (name, key, description, base price, included-modules checkboxes, and a "Public" switch). The module checkboxes are populated from the read-only module catalog.

## Key files

| File | Responsibility |
|------|----------------|
| `src/app/(dashboard)/packages/page.tsx` | The whole feature UI: table, search, create/edit drawer, form, API calls. |
| `src/lib/endpoints.ts` | `ADMIN_ENDPOINTS.PACKAGES`, `ADMIN_ENDPOINTS.PACKAGE(id)`, `ADMIN_ENDPOINTS.MODULES` constants. |
| `src/lib/api.ts` | Axios client — base URL `/api/v1`, Bearer-token injection, 401 auto-refresh. |
| `src/lib/types.ts` | `Package`, `PackageModule`, `Module` TypeScript types. |
| `src/lib/apiError.ts` | `applyApiErrorToForm` (maps field errors onto the form), `getApiErrorMessage`. |
| `src/lib/format.ts` | `formatPrice`, `slugify`, `fieldRequired` helpers. |
| `src/i18n/en.ts` / `src/i18n/lo.ts` | The `packages` translation block. |
| `src/theme/themeConfig.ts` | Ant Design theme tokens (indigo `#6366F1`). |
| `internal/platform/admin/handler.go` (backend) | HTTP handlers: `ListPackages`, `GetPackage`, `CreatePackage`, `UpdatePackage`, `ListModules`. |
| `internal/platform/admin/types.go` (backend) | `PackageResponse`, `PackageModuleResponse`, `ModuleInfo`, and the create/update request shapes. |
| `internal/server/server.go` (backend) | Mounts the route groups and applies auth (see Gotchas). |

## Data flow

```
[Packages page]                     [api.ts axios]            [Go admin handler]        [control DB]
      |                                   |                          |                       |
  click Save  ── handleSubmit(values) ──> |                          |                       |
      |         POST /admin/packages  ──> api.post ── HTTP ───────>  CreatePackage ───────>  INSERT packages
      |         (or PUT /admin/packages/:id for edit)                UpdatePackage           + ReplacePackageModules
      |                                   |                          |                       |
      |  <──── { success, data, ... } <── response <──── HTTP <───── httputil.Success <────── rows
      |                                   |                          |                       |
  fetchPackages() re-runs GET /admin/packages, table re-renders
```

The page loads two lists on mount: `GET /admin/packages` (fills the table) and `GET /admin/modules` (fills the drawer checkboxes). On create/edit the form calls `POST` or `PUT`, then re-fetches the package list so the table shows fresh data. Every response is the standard envelope `{ success, data, error, meta }`; the code reads `data.data`.

## API contract

All paths are relative to `/api/v1` (the axios `baseURL`). Responses use the envelope `{ success, data, error, meta }` — on success the payload is in `data`; on error, `error` holds `{ code, message, details? }`.

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/admin/packages` | List all packages (each with its `modules` array). Fills the table. |
| POST | `/admin/packages` | Create a package. Body: `key`, `name`, `description`, `is_public`, `base_price`, `module_ids[]`. |
| GET | `/admin/packages/:key` | Get one package **by its `key`** (not id). Note: the frontend page does not currently call this. |
| PUT | `/admin/packages/:id` | Update a package **by its `id`** (UUID). Body: `name`, `description`, `is_active`, `is_public`, `base_price`, `module_ids[]`. |
| GET | `/admin/modules` | Read-only module catalog. Fills the drawer checkboxes. |

**id/key asymmetry — important:** `GET /admin/packages/:key` reads by the string **key** (e.g. `professional`), while `PUT /admin/packages/:id` updates by the **UUID id**. They are different identifiers on purpose; do not swap them. In `page.tsx`, `handleSubmit` correctly calls `ADMIN_ENDPOINTS.PACKAGE(editingPackage.id)` for the update.

**No DELETE:** there is no delete endpoint. To retire a package, set it inactive via `PUT` (`is_active: false`) — the update handler already toggles that field.

**Modules are read-only:** there is only `GET /admin/modules`. No create/update/delete. To change what modules exist, edit the module catalog in the control database directly (or via a backend migration), not through this UI.

**package_modules relationship:** a package links to modules through a join. On create/update the frontend sends `module_ids` (the ids the super-admin checked), and the backend's `ReplacePackageModules` **replaces** the whole set for that package. In responses, each package carries a `modules` array of `PackageModuleResponse` = `{ module_id, module_name, is_included }`. The UI only counts/pre-selects entries where `is_included === true` (see the table's module-count column and `handleOpenEdit`, which maps `pkg.modules.filter(m => m.is_included)`).

## i18n

Feature strings live under the top-level **`packages`** key in both `src/i18n/en.ts` (line ~173) and `src/i18n/lo.ts` (line ~171). It contains `title`, `newPackage`, `editPackage`, `packageName`, `packageKey`, `description`, `basePrice`, `includedModules`, `isPublic`, `createSuccess`, `updateSuccess`, `modulesCount`, `keyHint`, and a `placeholders` sub-object.

Some shared labels come from other blocks: `t.common.*` (edit, refresh, status, actions, active, inactive, save, create, cancel, search), `t.companies.modules` (the "Modules" column header), and `t.validation.slugInvalid`.

**To add or change a label:** edit **both** `en.ts` and `lo.ts` — add the same key to each `packages` block with the English and Lao text. The types are inferred from `en.ts`, so if a key exists in `en.ts` but is missing in `lo.ts`, TypeScript will complain. Reference it in the page as `t.packages.yourNewKey`.

## Customize it

**Change a label:** edit the `packages` block in `src/i18n/en.ts` and `src/i18n/lo.ts` (see i18n above). Never hardcode text in `page.tsx` — always use `t.packages.*` or `t.common.*`.

**Add a table column:** in `page.tsx`, add an entry to the `columns: ColumnsType<Package>` array (around line 170). For example, to show whether a package is public:
```ts
{ title: t.packages.isPublic, dataIndex: "is_public", key: "is_public",
  render: (v: boolean) => <Tag color={v ? "green" : "default"}>{v ? "Public" : "Private"}</Tag> },
```
Add the title string to both i18n files if it's new.

**Add a filter (beyond the existing name/key search):** the search is client-side in the `filteredPackages` `useMemo` (line ~91). Add a `useState` for your filter (e.g. `activeOnly`), render a control (a `Select` or `Switch`) in the toolbar `<div>` next to `SearchInput` (line ~278), and extend the `.filter()` predicate — e.g. `&& (!activeOnly || pkg.is_active)`.

**Add / change form validation:** validation lives in each `<Form.Item rules={[...]}>` inside the drawer (lines ~332–426). The key field already enforces `pattern: /^[a-z0-9_]+$/`. To require a description, add `rules={[{ required: true, message: fieldRequired(t, t.packages.description) }]}` to the description item. Note the backend also validates (`name` max 100, `key` max 50, `base_price >= 0`, `module_ids` min 1) — server-side errors are pushed back onto the form fields by `applyApiErrorToForm(err, form)` in `handleSubmit`.

**Add an action button (with aria-label + Tooltip):** follow the existing Edit button pattern in the `actions` column (line ~216). Wrap the `<Button>` in a `<Tooltip title={...}>` and always set `aria-label`:
```tsx
<Tooltip title={t.common.something}>
  <Button type="link" icon={<SomeIcon />} aria-label={t.common.something}
          onClick={() => handleThing(record)} />
</Tooltip>
```
Import the icon from `@ant-design/icons`.

**Restyle with the theme token instead of inline hex:** the indigo primary color is defined once in `src/theme/themeConfig.ts` as `colorPrimary: "#6366F1"`. Use Ant Design components with `type="primary"` (as the New Package button does) rather than writing `style={{ color: "#6366F1" }}` inline. If you need the color in custom CSS, read it from the theme token via `theme.useToken()` rather than pasting the hex.

**Change page size / pagination:** the table uses `pagination={defaultPagination(t)}` (line ~290), which reads `DEFAULT_TABLE_PAGE_SIZE` from `src/lib/constants.ts` (currently `10`). Change that constant to change the default for every table, or pass a custom object inline (e.g. `pagination={{ pageSize: 20, showSizeChanger: true }}`) for this table only. Note the list is fully loaded client-side, so paging is purely visual (see Gotchas).

**Add a new field to the create/edit drawer:** three places must stay in sync. (1) Add the field to `PackageFormValues` (line ~39) and add a `<Form.Item name="your_field">` in the drawer. (2) Include it in the POST body in `handleSubmit`'s create branch and the PUT body in the edit branch (lines ~127–147). (3) Pre-fill it in `handleOpenEdit` (`form.setFieldsValue`, line ~110). The backend must also accept the field — add it to `CreatePackageRequest` / `UpdatePackageRequest` in `internal/platform/admin/types.go` and persist it in the repository.

## Gotchas

- **Auth / permissions:** all three route groups require an admin JWT and role `superadmin`, `admin`, or `support` (`internal/server/server.go`, lines 171–175). The packages group also has `readOnlySupport` middleware, so a `support`-role user can read but not create/update. The modules group has **no** `readOnlySupport` (it's read-only anyway). The axios client auto-refreshes on 401 and redirects to `/login` if refresh fails — a 403 (wrong role) is *not* auto-handled and surfaces as an error message.
- **Full list fetched client-side, no server pagination:** `GET /admin/packages` and `GET /admin/modules` return the **entire** list in one call; there are no `page`/`per_page` params here. Search, filtering, and table paging are all done in the browser over the in-memory arrays. This is fine for a small number of packages/modules but would need real server pagination if the list grows large.
- **id vs key:** covered above — reads-by-one, updates-by-another. Easy to break if you refactor the endpoint helpers. The page relies on `editingPackage.id` for updates.
- **No delete:** there is no way to delete a package from UI or API. "Removing" a package means marking it inactive via `PUT`.
- **Key is create-only:** the key input is `disabled` while editing (line ~354) and the edit request never sends `key`. The key auto-generates from the name via `slugify(name, "_")` only during create (`handleNameChange`), so renaming a package later does not change its key.
- **Modules shown in the drawer are filtered to `is_active`:** inactive modules in the catalog won't appear as checkboxes (line ~410), even if an old package still references them. When editing such a package, an inactive included module cannot be re-shown or unchecked from the UI.
- **Module count in the table** counts only `is_included === true` entries (`record.modules?.filter(...)`), and uses optional chaining because `modules` could be missing — keep that guard if you touch that column.
