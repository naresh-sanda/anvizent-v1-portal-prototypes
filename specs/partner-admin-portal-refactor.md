# Partner Admin Portal — Screen Refactor Specification

- **V1 Package:** `anvizent-admin-console/src/portals/partner/`
- **Current State:** 11 top-level screens across 4 nav groups (`Clients`, `People`, `Commerce`, `Studio`, `Settings`), calling `M32` routes + `M30` operations.
- **Target State:** 9 clean, non-overlapping workspaces with unified tenant onboarding (**single canonical `TenantId` replacing dual `Client id` + `Tenant id`**), full role/user lifecycle, no raw vault/module jargon, and consistent table toolbars.

> **Dead Route Cleanup:** Remove unused `/studio/library/suggestion` from `M32_ROUTES` (`routes.ts:36`) or wire it if needed.

---

## Proposed Navigation Consolidation (11 → 9 Screens)

| Target Group | Target Screen | Consolidates Current Screen(s) | Key Improvements |
|---|---|---|---|
| **Clients** | **Clients** | `clients` + client quick-links to `licences`, `budgets`, `prices` | Searchable table + client detail drawer (status, budget, licence, admins, support) |
| **Clients** | **Client Onboarding & Requests** | `requests` + `direct-clients` | Single unified onboarding wizard (eliminates duplicate 7-field form) + filterable requests tracker |
| **Clients** | **Licences** | `licences` | Searchable/sortable renewal tracker with "Needs attention" filter & renewal request action |
| **People** | **Users & Roles** | `roles` + client-admin temp-password moved from `requests` | Tables first (tabs: **`Partner Users`** · `Partner Roles & Privileges` · `Tenant Admins`), inline Edit/Delete/Deactivate/Reset |
| **People** | **Support Assignments** | `support` (moved from `Settings` → `People`) | Dropdown pickers for Partner User & Client + confirmation on unlink |
| **Commerce** | **Pricing & Compute Rates** | `prices` | Tabs: `Client & Sub-Partner Pricing` · `Compute Rates`; percentage input; click-to-edit rows |
| **Commerce** | **Client Budgets** | `budgets` | Search/state filters, click-to-edit row, contextual `Lift pause` action, human billing period labels |
| **Platform & Infra** | **Config Propagations** | *(new controlled cascade)* | `Inherited & Partner Overrides` (adopt Platform packs, set permitted overrides) · `Tenant Rollout Status` (push to managed `TenantId`s) |
| **Platform & Infra** | **Infra Assignments** | *(new infra visibility & allocation)* | `Partner Pool Capacity` (view Platform quota + request increase) · `Tenant Allocations` (allocate compute/storage within ceiling) |
| **Studio** | **Connector & Library Studio** | `studio` | Split into 3 top tabs (`My Connectors` · `Shared Library` · `Library Suggestions`) instead of 1 mega-page |
| **Settings** | **Branding & Sign-In** | `brand` + `sign-in` *(or keep as 2 clean settings screens)* | Visual logo/color preview + real SAML/OIDC multi-provider SSO editor (no raw `${secret:...}` / `M04` copy) |

---

## CRUD, RBAC, Privileges & Assignments Matrix (`PARTNER` Scope)

Every action below is scoped strictly to the signed-in partner's own organization and its managed tenants (`TenantId`), enforced server-side with **no role escalation** (built-in Partner Admin vs. custom role screen/action privileges):

| Target Screen | CRUD Operations (C / R / U / D-Retire) | Privileges & Authorization | Assignments Covered |
|---|---|---|---|
| **Clients** | **R** tenant list/status/budget/failure detail *(edit via linked screens)* | `partner_client:read` (status board additionally gated by active tenant `supportAccess`) | Partner ↔ Managed Tenants (`TenantId`) |
| **Client Onboarding & Requests** | **C** onboard direct tenant / request tenant, request sub-partner, add tenant admin · **R** requests & tenant admins list · **U** edit direct tenant metadata · **D** cancel pending request, deactivate direct tenant / tenant admin | `partner_client:create`, `partner_direct_client:create` *(built-in admin / services partner only)*, `partner_request:manage` | Initial Tenant Admin & Support User ↔ Tenant (`TenantId`) |
| **Licences** | **R** tenant licence status & expiry · **C/U** request renewal / escalate *(read-only otherwise)* | `partner_licence:read` *(built-in admin only)*, `partner_licence:request_renewal` | Licences ↔ Managed Tenants (`TenantId`) |
| **Users & Roles** | **C** custom partner role, partner user · **R** roles & users lists · **U** edit role privileges, assign/change user role, reset/invite/temp password · **D** delete custom role, suspend/deactivate/remove partner user | `partner_role:manage`, `partner_user:manage`, `partner_user:reset_password` (cannot grant screens/privileges the caller lacks) | Partner User ↔ Partner Role & Screen Privileges; Tenant Admin credential management |
| **Support Assignments** | **C** create support link · **R** list links & tenant consent status · **U** reassign support user · **D** unlink support user (with confirm) | `partner_support:manage` | Partner Staff User ↔ Tenant (`TenantId`) Support User |
| **Pricing & Compute Rates** | **C/U** set buyer contract price, preview margin, request billing period change, set partner compute rate · **R** contracts, ceiling, unpriceable, rates · **D** cancel pending period change, reset custom compute rate to default | `partner_pricing:read`, `partner_pricing:write`, `partner_compute_rate:write` *(when granted by Super Admin)* | Contracts & Compute Rates ↔ Sub-Partner / Tenant (`TenantId`) |
| **Client Budgets** | **R** tenant budgets, spend, pause/alert state · **U** set budget/alert/pause thresholds, lift pause, manual pause, acknowledge alerts | `partner_budget:read`, `partner_budget:write` | Budget Thresholds ↔ Tenant (`TenantId`) |
| **Config Propagations** | **R** inherited platform packs, locked vs. overridable flags, tenant sync status · **C/U** adopt platform pack, configure permitted partner overrides, propagate partner bundle to managed tenants | `partner_config:read`, `partner_config:propagate` | Platform Defaults → Partner Overrides → Managed Tenants (`TenantId`) |
| **Infra Assignments** | **R** allocated partner compute/storage/region pool capacity · **C/U** allocate compute & storage quotas to managed tenants within partner ceiling, request capacity increase from Platform · **D** reclaim unused tenant quota | `partner_infra:read`, `partner_infra:allocate` | Platform Infra Pool → Partner Quota → Managed Tenants (`TenantId`) |
| **Connector & Library Studio** | **C** draft connector, new version, upload spec, library suggestion · **R** connectors, shared library, suggestions, checks, history · **U** edit draft/field map, run checks, submit for review · **D** delete/archive draft, withdraw review, cancel suggestion | `partner_studio:read`, `partner_studio:write`, `partner_studio:submit` | Connectors & Suggestions ↔ Partner Organization |
| **Branding & Sign-In** | **R** brand & SSO providers · **C/U** save brand (logo/color/subdomain), add/edit SAML/OIDC SSO provider, test SSO · **D** reset brand to default, delete SSO provider | `partner_brand:manage`, `partner_signin:manage` | White-label Brand & Identity Providers ↔ Partner Realm |

### Role-to-Menu Visibility (`PARTNER` Scope — per `AIP-Roles_Initial`)

Every partner (including **Anvizent Services**) has **2 default roles (`Partner Admin`, `Partner Developer`)** plus **Custom Partner Roles**. Higher levels never open a Tenant's Client Portal.

| Partner Role | Visible Sidebar Menus & Authority |
|---|---|
| **Partner Admin (Standard Partner)** | 8 workspaces (`Clients` read, `Onboarding & Requests` [request mode — goes to Super Admin], `Licences` read-only, `Users & Roles`, `Support Assignments`, `Pricing & Compute Rates`, `Client Budgets`, `Connector & Library Studio`, `Branding & Sign-In`). No `New Direct Tenant` auto-approve. |
| **Partner Admin (Anvizent Services)** | All 9 workspaces — same as Partner Admin **plus** `Direct Tenant Onboarding` (creates direct tenants & tenant admins approved immediately; billed via Anvizent Direct at Anvizent list price). |
| **Custom Partner Role** | Only the screens assigned to it. In `Users & Roles`: only roles within its own screens, never Partner Admin. In `Onboarding & Requests`: asks only, cannot issue tenant admin passwords. **Never** gets `Direct Tenant Onboarding`, `Licences`, or `Send Connector for Certification`. |
| **Partner Developer** *(default role)* | **0 Partner Admin screens** (can be linked to a Tenant as a Support User; assign a Custom Partner Role if portal screens are needed). |

---

## Screen-by-Screen Audit & Refactor Checklist

### 1. `clients` — Clients (`Clients`)
- **Routes:** `GET config.clientsUrl` (`/api/m32/clients`)
- **Missing Required Options:**
  - Search, filter (support access on/off, alert state, freshness), sort, and `Reload` button.
  - Client overview metadata (friendly client name, geography, status, contract, licence expiry, assigned admins).
  - Close button on the `failure-reason` detail card.
  - Quick links from each client card/row to manage its **Budget**, **Pricing**, **Licence**, and **Support Links**.
- **Unwanted / Misplaced Options:**
  - Display friendly tenant/object/run names (using canonical `TenantId` instead of raw `client_id`, `object_id`, `run_id`).
  - Clean internal copy (`"not on this document"` in `messages.ts:81-106`).
- **Duplicate / Overlapping Options:**
  - Budget summary overlaps with `budgets`; link directly to `budgets` for editing.

### 2. `direct-clients` — New Direct Client (`Clients`)
- **Routes:** `POST /api/m32/direct-clients/create`
- **Missing Required Options:**
  - **Complete Tenant + Initial Tenant Admin Onboarding & Activation Flow:** capture `Tenant Name`, canonical `TenantId` (auto-slug with optional override), `Geography` dropdown, and **Initial Tenant Admin Details** (`Admin Full Name`, `Admin Email`, optional `Support Email`, `Activation Method`: **72h Email Activation Link** or **Shown-Once Temporary Password**) with an inline **`Resend Activation Link`** action on pending tenants.
  - List of created direct tenants, edit/deactivate capability, configurable sign-in mode / channels (currently hardcoded `simple`, `copilot: false, teams: false`), multiple initial admins.
- **Unwanted / Misplaced Options:**
  - **Eliminate dual `Client id` + `Tenant id` fields** — unify into a single canonical **`TenantId`** (auto-generated from Tenant Name with optional override) and remove the redundant `Client id` input. Hide/auto-derive `Sign-in realm`.
  - Remove internal org jargon (`"Anvizent Services"`, `"Anvizent Direct"`, `"Anvizent super admin"` in `messages.ts:175-176`).
- **Duplicate / Overlapping Options:**
  - **Exact duplicate** of the 7-field **New client** form in `requests` (`screens.tsx:539-575`). Unify into one **Tenant Onboarding** drawer/wizard (using unified `TenantId`) that routes to `/direct-clients/create` or `request_client` based on partner capability.

### 3. `licences` — Licences (`Clients`)
- **Routes:** `GET /api/m32/licences`
- **Missing Required Options:**
  - Add `Reload`, search, sort by `Days left`, filter (`All` / `Needs attention` / `Active` / `Expired`).
  - Add **Request Renewal / Escalate** action (currently read-only despite lede saying `"so you can chase a renewal in time"`).
  - Show client display name and licence kind/ID columns.
- **Unwanted / Misplaced Options:**
  - Replace raw `client_id` with friendly Tenant name (`TenantId` as secondary identifier).

### 4. `requests` — Requests (`Clients`)
- **Routes:** `GET /requests`, `GET /client-admins`, `POST /client-admins/add`, `POST /client-admins/temporary-password`, `M30` `request_client`, `request_sub_partner`
- **Missing Required Options:**
  - Add `Reload` button (promised in `messages.ts:228`: `"shows here after a reload"`, yet missing!).
  - Add search, kind/status filters, rejection reason display, and **Cancel/Withdraw** pending request.
  - Replace raw `Client id` text field in **Client admin** form with a **Tenant (`TenantId`) dropdown** (data is already loaded via `loadClientAdmins`!), and unify `Client id` + `Tenant id` into a single **`TenantId`** on the onboarding form.
  - Replace free-text `Geography` and `Partner type` with dropdowns; add remove/deactivate client admin.
- **Unwanted / Misplaced Options:**
  - Move **Issue client admin temporary password** out of `Requests` into **Users & Roles → Client Admins** tab.
  - Move **Sub-partner** request into a clean `Sub-Partners` tab instead of mixing it into `Clients`.
- **Duplicate / Overlapping Options:**
  - Deduplicate 7-field client form with `direct-clients`; unify partner-admin approval visibility with `roles`.

### 5. `roles` — Roles and Users (`People`)
- **Routes:** `GET /roles`, `GET /users`, `POST /users/add`, `POST /users/password-reset`, `POST /users/temporary-password`, `M30` `create_partner_role`, `assign_partner_role`
- **Missing Required Options:**
  - **Edit & Delete** custom roles; **Deactivate / Suspend / Remove** partner users.
  - Search & filter on both Roles and People tables.
  - Put **tables first** with an `Add User` / `Create Role` button + inline row actions (`Assign Role`, `Send Reset Link`, `Issue Temp Password`, `Deactivate`) instead of burying tables beneath 5 stacked forms.
  - Show password-set status in `user-table` and filter `Issue temporary password` to eligible users only.
- **Unwanted / Misplaced Options:**
  - Auto-generate `Role id` from role name; hide raw `partner_id`.
- **Duplicate / Overlapping Options:**
  - Consolidate `Send password reset link` and `Issue temporary password` into one contextual `Reset / Invite` row action.

### 6. `prices` — Prices to the Level Below (`Commerce`)
- **Routes:** `GET /prices`, `POST /prices/preview`, `POST /margin`, `M30` `set_contract`, `request_billing_period`, `set_partner_compute_rate`
- **Missing Required Options:**
  - Search/filter buyers, click-to-edit rows in `price-table`, contract history, view/edit formula multiplier & packages, and **Reset compute rate to default**.
  - Confirmation dialog on cancelling a pending billing period change.
- **Unwanted / Misplaced Options:**
  - Rename screen from awkward `"Prices to the level below"` → **`Pricing & Compute Rates`**.
  - Accept discount as percentage (`15%`) instead of decimal fraction (`0.15`); stop synthesizing `k-${partner_id}-${buyer_id}` client-side.
  - Move `ComputeRateCard` into a dedicated `Compute Rates` tab.

### 7. `budgets` — Client Budgets (`Commerce`)
- **Routes:** `GET /budgets`, `POST /budgets/set`, `POST /budgets/lift`
- **Missing Required Options:**
  - Search and state filter (`All` / `Paused` / `Alert reached` / `Healthy`), click-to-edit table rows, timestamps on recent budget alerts, manual pause & alert acknowledgement.
  - Make **`Lift pause`** a contextual inline row action shown only for paused clients (remove the confusing always-visible standalone `Lift pause` form).
- **Unwanted / Misplaced Options:**
  - Map raw `billing_period` enums (`semi_annual`) to human labels (`Semi-annual`).

### 8. `studio` — Library and Connector Studio (`Studio`)
- **Routes:** `M32` `/studio/*` (13 routes)
- **Missing Required Options:**
  - Split the 3 vertically stacked mega-sections into top tabs: **`My Connectors`** · **`Shared Library`** · **`Library Suggestions`**.
  - Add **Delete / Archive draft connector**, connector search & state/software filters, free-text search in Shared Library, pagination (replace `"Showing first N of M"` cap), `Reload` button per tab, and **Cancel/Withdraw** waiting suggestion.
- **Unwanted / Misplaced Options:**
  - Replace raw 5-token space-separated `readStreams` textarea with a structured stream-row builder (add/edit/remove rows with labeled inputs).
  - Remove internal dev-status note (`runnerNote`: `"The check runner is not built yet..."`).
- **Duplicate / Overlapping Options:**
  - Remove duplicate `ReadRulesView` rendered directly underneath the editable `ConnectorFields` form in `ConnectorDetailCard` (`studio.tsx:442,462`).

### 9. `brand` — White-Label (`Settings`)
- **Routes:** `GET /brand`, `M30` `set_white_label`
- **Missing Required Options:**
  - Live logo image preview + upload, native color picker synced with hex input + hex validation, **Reset to default brand**, and `Reload` button.
- **Unwanted / Misplaced Options:**
  - Remove redundant single-row `brand-table` directly above the pre-filled form.
  - Remove internal placeholder copy (`"The Anvizent brand on this app stays a placeholder"`).

### 10. `sign-in` — Sign-In Mode (`Settings`)
- **Routes:** `GET /sign-in`, `M30` `set_partner_sign_in`
- **Missing Required Options:**
  - Parse and pre-fill existing SSO provider fields (`entity`, `url`, `sp` — currently dropped in `presentSignIn`, `model.ts:541-546`).
  - Support adding/editing/deleting multiple SSO providers, OIDC alongside SAML, certificate/metadata XML upload, **Test SSO Connection**, client-side required checks, and `Reload`.
- **Unwanted / Misplaced Options:**
  - Remove raw vault reference input (`${secret:...}` via `requireSecretRef`) — accept certificate upload/paste server-side.
  - Remove internal **`M04`** code from copy (`messages.ts:418`).

### 11. `support` — Support Links (`Settings` → move to `People`)
- **Routes:** `GET /support`, `M30` `link_support`, `unlink_support`
- **Missing Required Options:**
  - Replace all 3 free-text fields (`Partner user email`, `Client id`, `Support user email`) with dropdown pickers (using **Tenant (`TenantId`)** instead of raw `Client id`).
  - Add search, filter, `Reload`, confirmation modal before `Remove link`, and clear form inputs after saving.
- **Unwanted / Misplaced Options:**
  - Move out of `Settings` into **`People`** (or **`Clients`**).
