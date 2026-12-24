# Super Admin Portal — Screen Refactor Specification

- **V1 Package:** `anvizent-admin-console/src/portals/superadmin/`
- **Current State:** 17 top-level screens across 4 nav groups (`Organization`, `Commerce`, `Governance`, `Platform`), calling 74 `M31` routes + 3 `M30` operations.
- **Target State:** 11 cohesive, tabbed workspaces with complete CRUD, searchable pickers, **unified `TenantId` (retiring separate `ClientId`)**, unified approvals, and zero internal jargon.

---

## Proposed Navigation Consolidation (17 → 11 Screens)

| Target Group | Target Screen | Consolidates Current Screen(s) | Key Tabs / Structure |
|---|---|---|---|
| **Organization** | **Partners** | `partners`, `add-partner`, `auto-approve` | `Directory & Tree` · `Partner Types` · `Client–Partner Links` · `Onboarding Policies` |
| **Organization** | **Users & Roles** *(dedicated home)* | `AddStaff` moved out of `support` | `Platform Users` · `Platform Roles & Reviewers` · **`Partner Users`** |
| **Commerce** | **Pricing & Packages** | `prices`, `packages` | `Price Book` · `Packages` |
| **Commerce** | **Contracts & Margin** | `contracts`, `margin` | `Contracts` · `Margin & Unpriceable` (single `/margin/list` fetch) |
| **Commerce** | **Client Budgets** | `budgets` | `Current Budgets & Usage` · `Reductions History` |
| **Commerce** | **Licences** | `licences` | `Active Licences` · `Pending Approvals` · `Issue Licence` · `Offline Files` |
| **Governance** | **Approvals** | `approvals` (+ links to licence/library/connector reviews) | `Waiting Queue` · `Decision History` |
| **Governance** | **Library Review** | `library-review` | `Curated Queue` · `Partner Suggestions` · `Rights & Permissions` · `History` |
| **Governance** | **Connector Certification** | `connector-review` | `Pending Review` · `Certified Connectors` · `History` |
| **Governance** | **Audit Log** | `audit` | `Audit Events` (with expandable row payload + CSV export) |
| **Platform** | **User Support** | `support` (minus `AddStaff`) | `Account Lookup & Actions` · `Support History` |
| **Platform** | **Config Propagations** | `packs` upgraded into controlled cascade | `Platform Default Packs` · `Partner Rollout Status` · `Override Policies` |
| **Platform** | **Infra Assignments** | `compute` upgraded into hierarchical infra allocation | `Platform Infra Pools` · `Partner Allocations` · `Tenant Overrides` |
| **Platform** | **Email Service** | `email` | `Email Configuration & Test` |

---

## CRUD, RBAC, Privileges & Assignments Matrix (`PLATFORM` Scope)

Every action below requires an active `PLATFORM`-scoped privilege enforced server-side in `anvizent-admin-services` (with 4-eyes / maker-checker enforced where noted and zero privilege escalation):

| Target Screen | CRUD Operations (C / R / U / D-Retire) | Privileges & Authorization | Assignments Covered |
|---|---|---|---|
| **Partners** | **C** partner + **initial Partner Admin (with activation link / temp-password dispatch)**, partner type, tenant–partner link · **R** tree/list/detail (including partner admins & activation status) · **U** edit partner, trusted flag, type label, auto-approve policy, **resend activation link** · **D** suspend/retire partner, retire/unretire type, unlink tenant | `partner:read`, `partner:write`, `partner_type:manage`, `policy:manage` | Partner ↔ Parent Partner, Partner ↔ Tenant (`TenantId`), **Initial Built-in Partner Admin provisioning & activation handoff** |
| **Users & Roles** | **C** platform user (`Super Admin`, `Staff`, `On-call`, `Security`), partner admin user, assign `Anvizent Reviewer` · **R** platform users, roles & **partner users directory (filterable by Partner)** · **U** edit user role, grant/revoke `Anvizent Reviewer`, resend activation, reset link · **D** deactivate/suspend user | `staff:read`, `staff:manage`, `role:manage`, `support:act` (no self-escalation or removing last Super Admin) | Platform User ↔ Platform Role & `Anvizent Reviewer`; Partner User ↔ Partner Organization |
| **Pricing & Packages** | **C** price book entry, package · **R** list/filter/detail · **U** edit price/validity, edit package · **D** expire/delete price entry, retire package | `pricing:read`, `pricing:write`, `package:manage` | Data Products ↔ Packages, Price Book ↔ Geography/Currency |
| **Contracts & Margin** | **C** contract · **R** contracts, margin, unpriceable, CSV export · **U** edit contract terms · **D** terminate/archive contract | `contract:read`, `contract:write`, `margin:read` (audited) | Contracts ↔ Partner / Tenant (`TenantId`) & Packages |
| **Client Budgets** | **C/U** budget reduction · **R** current budget/spend & history · **D** *(N/A — audited reductions)* | `budget:read`, `budget:reduce` | Budget Limits ↔ Tenant (`TenantId`) |
| **Licences** | **C** issue licence, upload offline file · **R** list/detail/download licence & history · **U** renew, change envs/products, reissue enrolment token · **D** revoke licence (4-eyes) | `licence:read`, `licence:manage`, `licence:approve` (distinct approver from requester) | Licences ↔ Tenant (`TenantId`), Environments & Data Products |
| **Approvals** | **R** waiting queue, detail, history · **U** approve / reject (single & bulk) · **D** *(N/A — immutable record)* | `approval:read`, `approval:decide` | Request Maker vs. Platform Approver |
| **Library Review** | **R** queues, suggestions, rights, history · **U** take/decline suggestion, approve/reject page, grant/refuse rights · **D** unpublish/revoke approved page | `library_review:read`, `library_review:decide` (graceful read-only if viewer) | Partner Suggestions & Rights Requests ↔ Reviewer |
| **Connector Certification** | **R** pending & certified lists, spec/checks/history · **U** certify/reject · **D** revoke certification | `connector_review:read`, `connector_review:decide` | Partner Connectors ↔ Certifier |
| **Audit Log** | **R** filterable audit log, full payload drawer, CSV export *(read-only, immutable)* | `audit:read`, `audit:export` | Tracks every actor, role, privilege & target |
| **User Support** | **R** lookup tenant/partner/staff users & history · **U** reset link, temp password, override password, change email, unlock/force sign-out | `support:read`, `support:act` (reason/ticket mandatory; cannot impersonate) | Support Actions ↔ Target User (`TenantId` / Partner) |
| **Config Propagations** | **C** draft/publish platform default pack · **R** packs, partner rollout status & diff, override policies · **U** propagate to partners, edit locked vs. overridable rules · **D** retire pack | `config:read`, `config:propagate` | Platform Default Packs & Override Policies ↔ Partners → Tenants |
| **Infra Assignments** | **C** provision/allocate infra pool, assign partner quota · **R** pool utilization, partner quotas, tenant overrides · **U** scale pool, edit partner quota, edit tenant override · **D** reclaim unused quota, reset tenant override to default | `infra:read`, `infra:allocate` | Platform Compute/Storage/Region Pools ↔ Partners ↔ Tenants (`TenantId`) |
| **Email Service** | **C/U** configure SMTP/SendGrid, send test email · **R** current config & test timestamp · **D** disable email service (with confirm) | `email:manage` | Outgoing Email Provider ↔ Platform Activation & Alerts |

### Role-to-Menu Visibility (`PLATFORM` Scope — per `AIP-Roles_Initial`)

Per `AIP-Roles_Initial`, the Super Admin Portal has **one sign-in role (`Super Admin`)** plus one **named responsibility (`Anvizent Reviewer`, a named Super Admin — not a separate login)**. Non-portal platform roles (`Anvizent Staff`, `Anvizent On-call`, `Anvizent Security`) are managed in **Anvizent Staff** and have no Super Admin portal screens.

| Platform Role / Responsibility | Visible Sidebar Menus & Authority |
|---|---|
| **Super Admin** | 11 workspaces (**Act** on Partners, Staff, Pricing & Packages, Contracts, Budgets, Licences [2nd Super Admin required to revoke/downgrade], Approvals, User Support, Compute/Packs/Email; **Read-only** on Margin, Library Review, Audit Log; **Hidden**: `Connector Certification` unless named Reviewer). Cannot sign in as another user or open a tenant portal. |
| **Super Admin + Anvizent Reviewer** *(named responsibility)* | All 12 workspaces — gains **Decide** on `Library Review` (never on a page they proposed) and **Read + Certify** on `Connector Certification` (plus Vendor Graph publication). |
| **Anvizent Staff / On-call / Security** *(non-portal roles)* | **0 Super Admin screens** — managed under `Anvizent Staff` directory (Staff: vendor graphs, env setup, go-live; On-call: 2-person disaster declaration/restore; Security: co-signs early backup deletion). |

---

## Screen-by-Screen Audit & Refactor Checklist

### 1. `partners` — Partners (`Organization`)
- **Routes:** `M31` `/partners/list`, `/partner-types/*`, `/partners` · `M30` `set_partner_trusted`
- **Missing Required Options:**
  - **Complete Partner + Initial Partner Admin Creation & Activation Flow:**
    - Creating a partner must capture both **Partner Details** (`Partner Name`, `Partner Type`, `Parent Partner` picker, `Trusted`, `Services Partner for Direct Tenants`) **and Initial Partner Admin Details** (`Admin Full Name`, `Admin Email`, role = `Built-in Partner Admin`, `Activation Method`: **Email Activation Link (72h)** or **Shown-Once Temporary Password** fallback if email is not configured).
    - Display **Primary Partner Admin** and **Activation Status** (`Active` / `Pending Activation`) in the Partners directory table, with an inline **`Resend Activation Link`** action until the admin completes first sign-in and continues onboarding tenants/users in the Partner Admin Portal.
  - Edit partner (name, type, parent, services flag) and suspend/deactivate/retire partner.
  - Partner detail drawer (list of Partner Admins & activation state, sub-partners, managed tenants, SSO mode, branding).
  - Search/filter on partner tree; dropdown pickers for `Parent partner` and `Trusted flag -> Partner` (currently raw text inputs despite `/partners/list` already being loaded).
  - Auto-refresh partner tree after saving trusted flag (`screens.tsx:403-405`).
  - Confirmation modal on `Un-retire` partner type.
- **Unwanted / Misplaced Options:**
  - Remove internal copy (`"load from the list route"`, `"M30 operation"`, `"M31 does not have a separate route"`).
  - Move `Partner Types` CRUD into a dedicated tab instead of stacking 5 forms vertically.
  - Auto-generate or make slug `Partner id` / `Type id` optional/advanced.
- **Duplicate / Overlapping Options:**
  - Consolidate `add-partner` and `auto-approve` into tabs under `Partners`.

### 2. `add-partner` — Add a Partner to a Client (`Organization`)
- **Routes:** `M31` `/client-partners/list` · `M30` `request_client_partner`
- **Missing Required Options:**
  - Dropdown pickers for `Tenant` (`TenantId`) and `Partner` (replace raw `Client id` / `Partner id` text inputs).
  - View **active** client–partner links, unlink/remove partner, and cancel/withdraw pending proposals.
  - Search/filter on pending links table.
- **Unwanted / Misplaced Options:**
  - Remove `"M31 has no route for this... M30 operation request_client_partner"` copy.
  - Fold into a `Client–Partner Links` tab inside **Partners** (remove standalone top-level nav item).
- **Duplicate / Overlapping Options:**
  - Pending `client_partner` requests overlap with `approvals`; add deep-link to decide in `Approvals`.

### 3. `auto-approve` — Sub-Partner Auto-Approve (`Organization`)
- **Routes:** `M31` `/settings/sub-partner-auto-approve/read`, `/settings/sub-partner-auto-approve`
- **Missing Required Options:**
  - Surface load errors instead of silently swallowing `.catch(() => undefined)` (which falsely shows `Now: off`).
  - Show last-updated actor/timestamp and require a reason on change.
- **Unwanted / Misplaced Options:**
  - Remove `"load from the read route"` copy.
  - Fold this single boolean into an `Onboarding Policies` tab inside **Partners** (remove standalone top-level nav item).
- **Duplicate / Overlapping Options:**
  - Overlaps with partner `Trusted` flag and `approvals` policy.

### 4. `prices` — Price Book (`Commerce`)
- **Routes:** `M31` `/prices/book/list`, `/prices/book`
- **Missing Required Options:**
  - Add missing **`Valid to`** column to the table (`screens.tsx:843-850`).
  - Click-to-edit row, expire/end-date/delete price entry, search/filter (product, geography, currency, active/expired), pagination.
  - Dropdowns for `Data product`, `Geography`, and `Currency`; clear form and reload server list on save (fix duplicate session-row append bug).
- **Unwanted / Misplaced Options:**
  - Remove `"load from the list route"` copy and manual `Entry id` slug entry.
- **Duplicate / Overlapping Options:**
  - Tab alongside `packages` under **Pricing & Packages** so shared product/currency pickers stay consistent.

### 5. `packages` — Packages (`Commerce`)
- **Routes:** `M31` `/packages/list` · `M30` `create_package`
- **Missing Required Options:**
  - Display `stored.error` from `/packages/list` (currently ignored at `screens.tsx:883`).
  - Add missing **`Data products`**, **`Market`**, **`Problem`**, and **`Customer type`** columns to the table.
  - Add edit, retire/deactivate, detail view, search/filter, pagination, and multi-select product picker (replace comma-separated text box).
  - Clear form and reload server list on save.
- **Unwanted / Misplaced Options:**
  - Remove `"M31 has no package route... M30 operation create_package"` copy.
- **Duplicate / Overlapping Options:**
  - Pair as a tab with `prices` under **Pricing & Packages**.

### 6. `contracts` — Contracts (`Commerce`)
- **Routes:** `M31` `/contracts/list`, `/contracts`, `/margin/list`
- **Missing Required Options:**
  - Display `stored.error` from `/contracts/list` (currently ignored at `screens.tsx:962`).
  - Add missing **`Multiplier`**, **`Packages`**, **`Billing period`**, and **`Starts on`** columns.
  - Add click-to-edit, terminate/archive contract, search/filter, pagination, and pickers for `Buyer` and `Packages`.
  - Reload contracts & margins on save; clear form on save.
- **Unwanted / Misplaced Options:**
  - Replace internal **`D44 formula`** label with `"Formula-based pricing"`; accept percentage (`10%`) instead of decimal fraction (`0.10`).
  - Remove `"load from the list route"` copy.
- **Duplicate / Overlapping Options:**
  - Both `contracts` and `margin` call `/margin/list` (which writes an audit entry every load!). Consolidate into **Contracts & Margin** tabs sharing one load.

### 7. `margin` — Margin (`Commerce`)
- **Routes:** `M31` `/margin/list`
- **Missing Required Options:**
  - Add **Export CSV**, Clear Filters button, search, sorting (e.g. below-cost first), and filters for currency / billing period / below-cost only.
  - Add click-through from client/unpriceable rows to edit that client's contract or price book entry.
  - Show Partner and Tenant **names** (with canonical `TenantId`, not dual raw `client_id` / `partner_id` codes) and wire unused `Partner chain` column if returned.
- **Duplicate / Overlapping Options:**
  - Merge as a tab inside **Contracts & Margin**.

### 8. `budgets` — Budget Reduction (`Commerce`)
- **Routes:** `M31` `/budgets/list`, `/budgets/reduce`
- **Missing Required Options:**
  - Display `stored.error` from `/budgets/list` (`screens.tsx:1235`).
  - Show the client's **current budget, spend, and currency** before reducing it.
  - Replace raw `Client id` text box with a **Tenant (`TenantId`) picker**; add confirmation modal before reducing; add timestamp/actor columns, search/filter, and pagination; clear form after submit.
- **Unwanted / Misplaced Options:**
  - Remove `"audited for M23 to apply. M23 applying it is not part of this screen"` jargon.

### 9. `compute` — Compute Sizes and Rates (`Commerce` → move to `Platform`)
- **Routes:** `M31` `/compute/read`, `/compute/defaults`, `/compute/client`, `/compute/client/save`, `/compute/rate`, `/compute/permission`
- **Missing Required Options:**
  - Add **Reset client to defaults** button; auto-load client sizes on select (remove extra "Load" button).
  - Add inline click-to-edit on Default Rates and Partner Permissions tables; add delete/retire currency rate; add confirmation when revoking partner rate permission.
- **Unwanted / Misplaced Options:**
  - Split into 3 clean tabs (`Default & Client Cluster Sizes` · `Compute Rates` · `Partner Rate Permissions`) and move Spark cluster sizing out of **Commerce** into **Platform** (or keep only rates/permissions in Commerce).

### 10. `licences` — Licences (`Commerce`)
- **Routes:** `M31` `/licences/list`, `/issue`, `/renew`, `/change`, `/revoke`, `/decide`, `/usage-file/load`, `/enrolment-file/load`
- **Missing Required Options:**
  - Add search, status/kind/expiring-soon filters, and pagination to the 11-column table (trim visible columns + move details to drawer).
  - Add **Re-download licence file** and **Replace/Reissue enrolment token** actions (promised in help text at `messages.ts:755` but missing in UI!).
  - Add **Cancel** button on `Refuse request` form (`screens.tsx:3821-3832`); add confirmation modal before approving a revoke/downgrade.
  - Add licence decision history; replace 64KB raw textarea with `<input type="file">` upload for offline files; replace raw `Client id` and comma-separated `Data products` with **Tenant (`TenantId`)** and Data Product pickers; fix `changeBody` bug that prevents clearing all data products.
- **Unwanted / Misplaced Options:**
  - Split the 5 vertically stacked workflows into tabs (`Licences` · `Pending 4-Eyes Approvals` · `Issue Licence` · `Offline Files`).

### 11. `approvals` — Approval Queue (`Governance`)
- **Routes:** `M31` `/approvals/list`, `/approvals/history`, `/approvals/decide`
- **Missing Required Options:**
  - Add detail drawer for each pending request (full client/partner/admin info instead of raw IDs).
  - Add search, refresh, pagination, bulk approve/reject, and include `Client`, `Partner`, and `Requested by` in Decided History.
- **Unwanted / Misplaced Options:**
  - Map raw status enums (`pending_anvizent_approval`) to human-readable status badges.
- **Duplicate / Overlapping Options:**
  - Act as the primary Governance hub linking to pending items in `Licences`, `Library Review`, and `Connector Certification`.

### 12. `library-review` — Library Review (`Governance`)
- **Routes:** `M31` `/library-review/*` (12 routes)
- **Missing Required Options:**
  - Split the 700-line vertical stack into 4 tabs (`Curated Queue` · `Partner Suggestions` · `Rights & Permissions` · `Decision History`).
  - Add search, pagination, and Clear Filters across all 4 tabs (including `Partner Suggestions` and `History`).
  - Add view & unpublish/revoke for already-approved library pages.
- **Unwanted / Misplaced Options:**
  - Hide raw `Content fingerprint` hash behind an expandable technical section; remove `"Connectors public runtime"` jargon.

### 13. `connector-review` — Connector Certification (`Governance`)
- **Routes:** `M31` `/connector-review/list`, `/detail`, `/approve`, `/reject`
- **Missing Required Options:**
  - Add search, partner/software filters, and pagination on the queue, `left_out`, and `history` tables.
  - Add a **Certified Connectors** tab (view certified connectors, inspect details, revoke certification).
  - Gracefully show read-only mode for non-reviewer super admins (consistent with `library-review`).
- **Unwanted / Misplaced Options:**
  - Collapse technical `spec_hash`, `Connector id`, and raw pagination params into an expandable `Technical Spec Details` accordion.

### 14. `audit` — Audit Log (`Governance`)
- **Routes:** `M31` `/audit/list`, `/audit/export`
- **Missing Required Options:**
  - Add expandable row detail drawer showing **all** audit payload keys (currently only 10 hardcoded `detailLabels` are shown and the rest are dropped).
  - Add page-size selector (`25 / 50 / 100`), native date pickers with validation (`From <= To`), and full-export warning/streaming support.
- **Unwanted / Misplaced Options:**
  - Remove `"audited in M30"` internal jargon (`messages.ts:465`).

### 15. `support` — User Support (`Platform`)
- **Routes:** `M31` `/support/*` (10 routes) + `/staff/roles/list`, `/staff/add`
- **Missing Required Options:**
  - **Extract `Add Anvizent Staff` to its own `Anvizent Staff` screen under `Organization`**, and add the missing **Staff Directory, Edit Role, and Deactivate/Remove Staff** capabilities.
  - Add **Change Email** for Partner/Staff users (currently Client users only), plus **Unlock / Force Sign-Out**.
  - Add search, filter, and pagination to `Done so far` history.
  - Fix `AccountReset` UX where the `Send a new temporary password` button sits outside the form and silently reads the `Reason` input from the Reset Link form above it.
- **Duplicate / Overlapping Options:**
  - Merge Client User Support and Staff/Partner Account Support into a tabbed or unified `User Lookup` workflow with shared reset/temp-password/override actions.

### 16. `email` — Email Service (`Platform`)
- **Routes:** `M31` `/email/read`, `/email/save`, `/email/test`
- **Missing Required Options:**
  - Surface `/email/read` errors instead of swallowing `.catch(...)` (`screens.tsx:3064`).
  - Add **Disable / Clear Email Configuration** action with confirmation.
  - Validate required SMTP host & initial secret client-side; display last-updated actor & timestamp.

### 17. `packs` — Defaults Packs (`Platform`)
- **Routes:** `M31` `/options/packs/list`, `/preview`, `/publish`, `/retire`
- **Missing Required Options:**
  - Add an **Option Catalog Picker** (searchable dropdown with allowed values/types instead of typing raw `OPT-001`).
  - Add **Clone from existing version** to seed a new draft instead of retyping every option.
  - Add confirmation modals on irreversible **Publish** and **Retire** actions; add collapsible version accordions + search.
- **Unwanted / Misplaced Options:**
  - Remove developer name from UI copy (`messages.ts:682`: `"An option that still needs Raj cannot go in a pack."` → `"Options pending platform approval cannot be added to a pack."`).
