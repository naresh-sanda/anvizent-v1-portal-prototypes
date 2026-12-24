# Client Admin Console — Screen Refactor Specification

- **V1 Package:** `anvizent-client-admin-console/src/` (currently hosted inside `anvizent-client-portal`)
- **Current State:** 14 screens (plus `connections` & `sizing` misplaced in the `Administer` nav group).
- **Target State:** Clean, role-aligned Client Admin workspace with mega-pages tabbed, **unified `TenantId` (no raw `client_id` columns or dual IDs)**, personal/all-role tools moved to the shared shell, DevOps/engineering tools moved to Data Studio, and all maker-checker approvals unified in `Inbox`.

---

## Workspace Boundary Corrections

| Screen / Feature | Current Location | Target Location | Reason |
|---|---|---|---|
| `inbox` | Client Admin Console / `Administer` | **Shared Client Portal Shell** (top-level / header badge) | `PERSON_IDS` — used by all roles, not just Client Admins |
| `delegations` | Client Admin Console / `Administer` | **Shared User Profile / Inbox → Delegations** | Business users, analysts, and engineers delegate their own approvals |
| `MyLanguageCard` (`/me/language`) | Inside `languages` (`Administer`) | **Shared User Profile / Header Settings** | Personal user preference, not admin configuration |
| `column-privacy` | Client Admin Console / `Analyze` nav | **Merge into `privacy` (`Administer` / Governance)** | Duplicates classes table, product columns, and approval UI |
| `environments` (Promote/Rollback/Hotfix/Bindings) | Client Admin Console / `Administer` | **Split: Env Inventory & Cost in Client Admin; Releases/Promote/Rollback/Bindings in Data Studio** | Release promotion & connection bindings are Data Engineering ops |
| `connections` & `sizing` | Data Studio package, `Administer` nav | **Data Studio Console / `Operate` or `Configure`** | Keep in Data Studio nav, not Client Admin |

---

## CRUD, RBAC, Privileges & Assignments Matrix (`TENANT` Scope)

Every operation is scoped strictly to the signed-in `TenantId`, gated by `TENANT`-level privileges and maker-checker rules (enforced server-side in `anvizent-client-admin-services` / `anvizent-admin-services`), with **no privilege escalation**:

| Target Screen | CRUD Operations (C / R / U / D-Retire) | Privileges & Authorization | Assignments Covered |
|---|---|---|---|
| **Users, Roles & Grants** | **C** user, custom role, option owner, data grant · **R** users, roles, owners, grants · **U** edit user name/role, edit role privileges, issue temp password · **D** suspend/remove user, delete custom role, remove option owner, revoke data grant | `tenant_user:manage`, `tenant_role:manage`, `tenant_grant:manage` (cannot grant screens or `acts_like` higher than caller) | User ↔ Role & Privileges; User ↔ Option Owner Role; User/Role ↔ Data Object Grants (`dw`, `dm`, `data_product`, `connection`) |
| **Support Access** | **R** support users & audit history · **U** enable/disable support access (with mandatory note & optional expiry) | `tenant_support:manage` | Partner Support User ↔ Tenant (`TenantId`) Access Window |
| **Platform Budget & Spend** | **R** current budget, spend, ceiling · **U** raise/update budget, alert & pause thresholds | `tenant_budget:read`, `tenant_budget:write` | Budget Policy ↔ Tenant (`TenantId`) |
| **Partner Relationships** | **C** request partner link · **R** active & pending partners · **U** agree/decline pending partner request · **D** unlink/revoke partner | `tenant_partner:manage` | Partner ↔ Tenant (`TenantId`) |
| **Alert Settings** | **C/U** watch-list checks, thresholds, channels, digest schedule, recipients, test alert · **R** settings & recipients · **D** remove recipient | `tenant_alerts:configure` | Notification Recipients ↔ Data Products & Channels |
| **Config Propagations & Options** | **R** incoming Platform/Partner propagated packs, locked vs. overridable rules, history · **U** adopt propagated pack, propose permitted tenant override (routed via `Inbox`), apply pack · **D** reset override to inherited default, withdraw pending | `tenant_options:read`, `tenant_options:propose`, `tenant_options:approve` (routed via `Inbox`) | Platform → Partner → Tenant (`TenantId`) Propagated Configs & Permitted Overrides |
| **Infra Assignments** | **R** allocated compute/storage/DB quotas & utilization from Platform/Partner · **C/U** allocate compute/storage across tenant environments & data products, manage network egress `AllowedServers`, request capacity increase · **D** remove egress server | `tenant_infra:read`, `tenant_infra:allocate` (`Client Admin`; `Engineer` read-only) | Partner/Platform Quota → Tenant (`TenantId`) Environments & Data Products |
| **Inbox** *(Shared Shell)* | **R** mine / cover / made queues, task detail, audit trail · **U** approve / reject / comment (single & bulk) · **D** withdraw own request | Available to all signed-in roles (`PERSON_IDS`); decision buttons gated by assignee/delegate privilege | Approval Tasks ↔ Assignee & Active Delegates |
| **Delegations** *(User Profile / Inbox)* | **C** create delegation · **R** given / received / all (admin) · **U** edit/extend delegation, admin max-days limit · **D** revoke delegation (with confirm) | Self-service for eligible approvers; `tenant_delegation:admin` for global view & limit | Approver ↔ Delegate User (scoped by Approval Kind & Data Product) |
| **Unified Privacy** | **C** privacy purpose, restricted grant, change proposal · **R** classes, product/column privacy, grants, parity, history · **U** edit class/threshold/settings/purpose · **D** delete purpose, revoke restricted grant, withdraw change | `privacy:read`, `privacy:propose`, `privacy:approve` (column-privacy tab role-scoped; maker-checker via `Inbox`) | Restricted Data Product Grants ↔ Users/Roles; Privacy Class ↔ Columns |
| **Retention** | **C** data class, policy, country template adopt, legal hold, restore/purge/thinning request · **R** policies, holds, tiers, certificates, history · **U** edit class/policy, classify table, archive/restore settings, run purge/restore · **D** delete policy, release hold, withdraw pending | `retention:read`, `retention:manage`, `retention:approve`, `retention:purge_execute` (maker-checker + confirmation on destructive runs) | Retention Policies & Legal Holds ↔ Tables / Data Classes |
| **Languages** | **C** enable language, propose translation/term/dimension, upload XLSX · **R** languages, translations, glossary, missing · **U** edit locale/fallback/settings, review/approve, resolve conflict, build views · **D** retire translation, unassign reviewer | `language:read`, `language:propose`, `language:review`, `language:admin` (personal `/me/language` open to all users in header) | Language Reviewers ↔ Target Languages |
| **Environments** | **C** request env, create release, promote, hotfix, refresh · **R** envs, releases, diff, cost, events · **U** rename env, settings, connection binding, real-values/export flags · **D** rollback, retire env, remove retired DB | `env:read`, `env:operate` (Data Studio), `env:admin` & `env:approve` (via `Inbox`) | Logical Connections & Releases ↔ Environments |
| **Licence** | **R** licence status, products, check-in, history · **C/U** upload licence file, download monthly usage file, re-check | `tenant_licence:read`, `tenant_licence:manage` | Licensed Products & Environments ↔ Tenant (`TenantId`) |

### Role-to-Menu Visibility (`TENANT` Scope — per `AIP-Roles_Initial`)

Per `AIP-Roles_Initial`, **Tenant Administration screens** (`Users, Roles & Company Responsibilities`, `Connections`, `Client Budget`, `Support Access`, `Partners`, `Alert Settings`, `Privacy Settings`, `Licence Management`) open **exclusively for `Client Admin`** (and Custom Client Roles explicitly granted them — never `Consolidation`).
Approval authority is governed separately by **Named Responsibilities** (7 tenant-wide: `Client Sponsor`, `Data Owner`, `Finance Controller`, `Data Steward`, `Privacy/Security Officer`, `Compliance/Legal`, `Language Reviewer`; 5 per-company: `Entity Owner`, `Finance Controller`, `Department Head`, `Data Steward`, `May Adjust`).

| Tenant Sign-in Role | Access in Client Admin Console (+ Shared Topbar `Inbox` & `My Profile`) |
|---|---|
| **Client Admin** | **Act** on all Tenant Admin screens (`Users, Roles & Company Responsibilities`, `Support Access`, `Platform Budget`, `Partners`, `Alert Settings`, `Privacy Settings`, `Retention`, `Languages`, `Environments & Cost`, `Options`, `Licence`). **Cannot** open `Column privacy` (belongs to Analyst & Business User), **cannot** receive a delegation (can end any), **cannot** approve in place of a named Data Owner or Finance Controller. 2nd Client Admin approval required for naming `Finance Controller`, `May Adjust`, or self-grants. |
| **Engineer** | No Tenant Admin screens; **Act** on `Retention` *(restore requests & approvals only)*, `Environments`, `Languages`, `Delegations`; **Named** on `Options` & `Inbox`. |
| **Analyst** | No Tenant Admin screens; **Act** on **`Column privacy`** (2nd Analyst approves), `Languages`, `Delegations`; **Named** on `Options` & `Inbox`. |
| **Business User** | No Tenant Admin screens; **Act** on **`Column privacy`** (2nd Business User approves), `Delegations`; **Read** on `Languages`; **Named** on `Options` & `Inbox`. |
| **Agentic Admin** *(AI Agent)* | No Tenant Admin screens; **Read** on `Languages`; **Named** on `Inbox` & `Options` — **NEVER approves or decides anything**. |
| **Viewer** | No Tenant Admin screens; **Read** on `Languages`; **Named** on `Inbox` & `Options` (read-only). |

---

## Screen-by-Screen Audit & Refactor Checklist

### 1. `users` — Users, Roles and Grants (`admin.tsx`, `roles.tsx`)
- **Routes:** `/users*`, `/roles*`, `/option-owners*`, `/grants`
- **Missing Required Options:**
  - Split into **4 tabs**: `Users` · `Custom Roles` · `Option Owners` · `Data Grants`.
  - Add search, filter, and pagination on all tables.
  - Add **inline row actions** on `users-list` (`Edit Name`, `Change Role`, `Issue Temp Password`, `Suspend/Remove`) — stop forcing admins to re-type emails into 3 separate forms below.
  - Add inline `Revoke` button on `grants-list`; replace raw text `grantee` and `object_id` with pickers; add user suspend/disable toggle.
- **Unwanted / Misplaced Options:**
  - Map `GRANTABLE_KINDS` raw keys (`data_product`, `dw`, `dm`, `connection`) to human labels (`Data Product`, `Data Warehouse`, `Data Mart`, `Connection`).
  - Group the 30 role-screen checkboxes in `RolesSection` by workspace (`Operate`, `Analyze`, `Administer`) with "Select all in group" toggles.

### 2. `support` — Support Access (`admin.tsx`)
- **Routes:** `GET /support-users`, `GET /support-users/history`, `M30 set_support_access`
- **Missing Required Options:**
  - Inline `Enable / Disable` row toggle on `support-list` (with confirmation + required note modal) instead of manually re-typing the email.
  - Search, filter, pagination on `support-history`, and optional time-limited expiry for support access.
- **Unwanted / Misplaced Options:**
  - Remove redundant ephemeral `support-saved` ("Saved in this session") table and raw `client_id` column (scope implicitly by signed-in `TenantId`).
- **Duplicate / Overlapping Options:**
  - Merge `support-list` and `support-now` into one live table showing every support user + current status.

### 3. `budget` — Budget Raise (`admin.tsx`)
- **Routes:** `GET /budget`, `POST /budget`
- **Missing Required Options:**
  - Show current period spend vs. budget progress bar and spend history.
  - Pre-populate existing budget, alert, and pause thresholds into the edit form; display currency on all inputs; add confirmation before lowering/changing pause threshold.
- **Unwanted / Misplaced Options:**
  - Remove raw `client_id` column from `budget-saved` (use session `TenantId`); rename clearly to **`Platform Budget & Spend`** to avoid confusion with `plan-versions`.

### 4. `partners` — Added Partner (`admin.tsx`)
- **Routes:** `GET /partners/pending`, `M30 request_client_partner`, `answer_partner_request`
- **Missing Required Options:**
  - Show **currently active linked partners** + revoke/unlink action.
  - Add inline `Agree` / `Decline` buttons on `partners-pending` rows (no manual `partner_id` copy-paste); reload pending list after submit; replace raw `partner_id` text box with partner picker.
- **Unwanted / Misplaced Options:**
  - Remove session-only `partners-saved` table and raw `client_id`/`partner_id` (standardize on session `TenantId`).
- **Duplicate / Overlapping Options:**
  - Surface pending partner requests in `inbox` as well.

### 5. `alert-settings` — Alerts Settings (`settings.tsx`)
- **Routes:** `GET/POST /alerts/settings`, `GET/POST /alerts/recipients`
- **Missing Required Options:**
  - Add **Send Test Alert** button, searchable **Data Product** dropdown for recipients, searchable **Time Zone** picker, and per-severity channel routing.
- **Duplicate / Overlapping Options:**
  - Cross-link directly with Data Studio's `alerts` screen (and avoid duplicating threshold editors in `options`).

### 6. `options` — Options (`settings.tsx`)
- **Routes:** `GET/POST /options`, `/pending`, `/history`, `/check`, `/withdraw`, `/reject`, `/packs`, `/packs/apply`, `/review`
- **Missing Required Options:**
  - Add category/domain tabs or filters, pagination on `options-history-list`, bulk save / reset-to-default, and typed controls (toggle for booleans, select for enums, number input for numbers instead of raw text boxes for everything).
  - Fix duplicate fetch of `GET /options/history` (`settings.tsx:706,710`).
- **Unwanted / Misplaced Options:**
  - De-emphasize raw option codes (`OPT-109`, `CDC-###`, `AGG-###`, `DC-###`) behind human-friendly option names.
- **Duplicate / Overlapping Options:**
  - Hide options that already have dedicated typed screens (`privacy` `OPT-109..235`, `alert-settings` thresholds) or render them as links to those screens; route approvals through `inbox`.

### 7. `inbox` — Inbox (`inbox.tsx` → move to Shared Shell)
- **Routes:** `GET /inbox`, `/count`, `/task`, `POST /inbox/decide`, `/withdraw`
- **Missing Required Options:**
  - Native date pickers (`from`, `to`), bulk approve/acknowledge, Close button on `TaskPanel`, and deep-link from each task to its underlying screen/entity.
- **Unwanted / Misplaced Options:**
  - Replace raw `owner_module` codes (`M46`, `M55`) with human domain labels (`Privacy`, `Environments`).
  - Move cryptographic `hash` column in `inbox-trail` behind an expandable `Audit Proof` toggle.

### 8. `privacy` & `column-privacy` — Unified Privacy (`privacy.tsx`, `columnPrivacy.tsx`)
- **Routes:** `GET/POST /privacy/*` and `/privacy/columns/*`
- **Missing Required Options:**
  - **Merge `privacy` and `column-privacy` into one tabbed Privacy workspace**: `Product & Column Privacy` · `Restricted Grants` · `Purposes` · `Privacy Settings` · `History` (with role-scoped permissions so non-admins only see allowed tabs).
  - Replace raw `column_name` text input with inline row `Change Class` action on each product's column table + bulk column classification.
  - Add product/column search, pagination, refresh, CRUD for privacy purposes, confirmation on removing restricted grants, and column-privacy change history.
- **Unwanted / Misplaced Options:**
  - Hide `OPT-109..235` codes; move `ParitySection` into an admin diagnostics sub-tab.
  - Route pending privacy approvals to `inbox`.

### 9. `retention` — Retention (`retention.tsx` — 25 routes!)
- **Routes:** 25 `/retention/*` routes
- **Missing Required Options:**
  - **Break 25+ stacked cards into 6 tabs**: `Policies & Templates` · `Data Classification` · `Legal Holds` · `Purge & Thinning` · `Archive & Restore` · `History`.
  - Wire the 2 orphaned backend routes in `routes.ts` that currently have **no UI**: `POST /retention/class` (create/edit data classes) and `POST /retention/withdraw` (withdraw pending policies/classifications).
  - Add edit/delete for policies, search/filter on all tables, **confirmation modal (`ConfirmStep`) before Purge Run and Thinning Purge Run**, and purge certificate PDF/CSV download.
- **Unwanted / Misplaced Options:**
  - Hide raw DB keys (`Anvizent_Company_Id`, `Anvizent_Data_Source_Id`) and move raw cloud bucket/KMS `key_ref` (`ArchiveCard`) to an Infrastructure/Storage tab; move retired-environment DB removal to `Environments`.
  - Route all 5 inline decision forms through `inbox`.

### 10. `delegations` — Delegations (`delegations.tsx` → User Profile / Inbox)
- **Routes:** `GET/POST /delegations`, `/revoke`, `/limit`
- **Missing Required Options:**
  - Add confirmation modal before revoking an active delegation, search/status filter (`Active` / `Expired` / `Revoked`), edit/extend delegation, and optional scheduled start date.

### 11. `languages` — Languages (`languages.tsx` — 24 routes!)
- **Routes:** `GET/POST /me/language` + 22 `/languages/*` routes
- **Missing Required Options:**
  - **Move `MyLanguageCard` to User Profile / Shell Header** (and change its raw text inputs to dropdowns of enabled languages/locales!).
  - **Split the remaining ~23 cards into 5 tabs**: `Enabled Languages & Locales` · `Translations Workbench` · `Glossary` · `Upload / Export` · `Engineering (Dimensions & Views)`.
  - Add approved glossary table (currently missing), search/filter on all tables, and inline row actions (`Edit`, `Review`, `Retire`) instead of picking IDs from separate dropdown cards.
- **Unwanted / Misplaced Options:**
  - Separate `dw_table`, `key_columns`, `wide_languages`, `Build Views`, and `Anvizent_Company_Id` into the `Engineering` tab (or Data Studio) so translators/admins never see schema internals.
  - Route translation/dimension/term approvals through `inbox`.

### 12. `environments` — Environments (`environments.tsx`)
- **Routes:** Currently uses 9 routes; **11 additional routes in `routes.ts` have NO UI!**
- **Missing Required Options:**
  - Wire the 11 missing routes into clean tabs (`Environments` · `Releases & Promotions` · `Refresh & Real Values` · `Diff & Cost`):
    - `/environments/rename`, `/environments/retire`, `/environments/connection`, `/environments/production-source`, `/environments/release`, `/environments/rollback/complete`, `/environments/refresh/run`, `/environments/real-values`, `/environments/export`, `/environments/export/off`, `/environments/diff`, `/environments/cost`.
  - Add confirmation modals before **Rollback** and **Hotfix**; replace raw `connection_id` / `change_id` / `data_products` text boxes with pickers; add search, filter, and refresh.
  - Absorb retired-environment DB removal from `retention`.

### 13. `licence` — Licence (`licence.tsx`)
- **Routes:** `GET /licence`, `POST /licence/upload`, `POST /licence/usage-file`
- **Missing Required Options:**
  - Add `Refresh / Re-check` button, native month picker (`type="month"`) for usage files, upload/download history table, and hide offline usage-file download section when licence kind is `online`.
