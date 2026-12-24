# Anvizent Intelligent Platform V1 — Portal Screen Refactor Master Plan

This folder contains the **consolidated screen-by-screen refactor specifications** and **standalone interactive HTML prototypes** for every portal and workspace console in `Anvizent-Intelligent-Platform-AIP-V1`, aligned with the official role & authority model in [`../reference/AIP-Roles_Initial/`](../reference/AIP-Roles_Initial/AIP%20Portal%20Screen%20Access%20Matrix.html) (`AIP roles and responsibilities by module`, Dec 22, 2026).

## Portal Refactor Documents & Standalone HTML Prototypes

Open [`index.html`](../index.html) directly in any browser (zero build or server required) to launch and present all 5 interactive portal prototypes.  
Assignable per-portal & per-service implementation checklists live in [`todos/README.md`](../todos/README.md).

| Portal / Console | V1 Package | Audited Screens | Target Structure | Refactor Spec | Interactive Prototype |
|---|---|---:|---|---|---|
| **Super Admin Portal** | `anvizent-admin-console` (`src/portals/superadmin`) | 17 | 12 tabbed workspaces (4 groups) | [`super-admin-portal-refactor.md`](super-admin-portal-refactor.md) | [`super-admin-prototype.html`](../prototypes/super-admin.html) |
| **Partner Admin Portal** | `anvizent-admin-console` (`src/portals/partner`) | 11 | 9 focused workspaces (4 groups) | [`partner-admin-portal-refactor.md`](partner-admin-portal-refactor.md) | [`partner-admin-prototype.html`](../prototypes/partner-admin.html) |
| **Client Admin Console** | `anvizent-client-admin-console` | 14 | 11 workspaces (+ Shared Inbox & Profile) | [`client-admin-portal-refactor.md`](client-admin-portal-refactor.md) | [`client-admin-prototype.html`](../prototypes/client-admin.html) |
| **Data Studio Console** | `anvizent-data-studio-console` | 12 | 13 workspaces (absorbing `aggregates` & Mart Studio) | [`data-studio-portal-refactor.md`](data-studio-portal-refactor.md) | [`data-studio-prototype.html`](../prototypes/data-studio.html) |
| **Insights Console** | `anvizent-insights-console` | 4 | 3 clean business-user workspaces | [`insights-portal-refactor.md`](insights-portal-refactor.md) | [`insights-prototype.html`](../prototypes/insights.html) |

---

## Platform-Wide Systemic Issues Found Across All 58 Screens

1. **Missing Core CRUD & Table Standards**
   - Most list tables lack **search, filters, sorting, pagination, and a `Reload` button**.
   - Most forms force users to **manually re-type raw IDs** (`client_id`, `partner_id`, `tenant_id`, `role_id`, `connector_id`, `answer_id`, `column_name`) instead of using **dropdown pickers or inline table row actions** (Edit / Deactivate / Delete / Revoke / Approve).
   - Several screens append session saves to `[...stored.rows, ...rows]` without reloading or deduplicating, and never clear inputs on submit.
   - Destructive actions (licence revoke approve, purge run, support link unlink, delegation revoke, rollback/hotfix) lack consistent confirmation modals.

2. **Fragmented Approval & Review Queues**
   - In **Super Admin**, approvals are split across 4 separate screens (`approvals`, `licences`, `library-review`, `connector-review`) plus a read-only copy on `add-partner`.
   - In **Client Portal**, a central `inbox` exists, yet 8+ screens (`privacy`, `column-privacy`, `retention`, `languages`, `plan-versions`, `data-quality`, `discovery`, `answer-corrections`) still embed bespoke inline Approve/Reject forms.

3. **Mega-Pages vs. Single-Toggle Pages**
   - **Mega-pages** stack 10–25+ forms/cards vertically with no tabs (`retention`, `languages`, `data-quality`, `library-review`, `licences`, `support`, `users`, `studio`).
   - **Micro-pages** dedicate an entire top-level nav item to a single boolean or 2-field form (`auto-approve`, `add-partner`, `budgets` reduction, `direct-clients`).

4. **Workspace & Navigation Boundary Leaks**
   - `connections` and `sizing` live in `anvizent-data-studio-console` but appear in the `Administer` nav group.
   - `column-privacy` lives in `anvizent-client-admin-console` but appears in the `Analyze` nav group.
   - `inbox` and `MyLanguageCard` (`/me/language`) are personal/all-role features buried inside `Administer`.
   - `aggregates` and `discovery`'s Mart Assistant (raw YAML/JSON) are data-engineering tools sitting inside `anvizent-insights-console`.
   - `Add Anvizent staff` is buried inside Super Admin `User support`.

5. **Internal Module Codes & Engineering Jargon in End-User UI**
   - Remove all references to `M04`, `M23`, `M30`, `M31`, `M32`, `M46`, `M55`, `D44 formula`, `"list route"`, `"read route"`, `"needs Raj"`, `"Connectors public runtime"`, raw `${secret:...}` strings, raw `Anvizent_Company_Id` / `Anvizent_Data_Source_Id`, and raw JSON `<pre>` payloads.

---

## Global Refactor Standards (Apply to Every Portal)

| Standard | Rule |
|---|---|
| **Unified `TenantId` (No Dual `ClientId` + `TenantId`)** | Standardize on **`TenantId`** as the single canonical client/tenant identifier across all portals, UI forms, pickers, tables, and V1 Java APIs/DTOs. Never ask users for both `Client id` and `Tenant id` on any screen; display friendly **Tenant Name** with `TenantId` as the canonical key (mapping to legacy `client_id` only at compatibility boundaries if needed). |
| **Full CRUD Lifecycle** | Every entity screen must support complete **Create**, **Read / List** (search, filter, sort, pagination, reload, detail drawer), **Update / Edit** (pre-populated drawer/form), and **Delete / Deactivate / Retire / Revoke** (with confirmation modal and audit reason where applicable). |
| **3-Level User & Role Management** | Every administrative level has its own dedicated **`Users & Roles`** screen: **Level 1 (Super Admin)** manages Platform Users (`Super Admin`, `Anvizent Staff`, `On-call`, `Security`), `Anvizent Reviewer` naming, and cross-partner `Partner Users`; **Level 2 (Partner Admin)** manages `Partner Users` (`Partner Admin`, `Partner Developer`, Custom Partner Roles) + `Tenant Admins`; **Level 3 (Client Admin)** manages `Tenant Users` (`Client Admin`, `Engineer`, `Analyst`, `Business User`, `Agentic Admin`, `Viewer`, Custom Roles) + Named Responsibilities + Data Grants. |
| **Config Propagations (Platform → Partner → Tenant)** | Controlled cascading propagation of versioned configuration defaults from **Platform → Partners → Tenants (`TenantId`)**, with explicit **Locked vs. Permitted Override** policies, rollout visibility, client-level review via `Inbox`, and audited overrides. |
| **Infra Assignments & Propagation (Inherited + BYOI)** | Hierarchical infrastructure propagation with **Bring Your Own Infra (BYOI)** support at every level: a **Partner** can inherit compute/storage pools from **Platform** OR register their own **Partner BYOI** infra (AWS/GCP/Azure/On-Prem) and propagate down; a **Tenant (`TenantId`)** can inherit from its **Partner** / **Platform** OR register **Tenant BYOI** infra (when permitted by policy) and assign it across environments & data products. |
| **3-Axis RBAC (`AIP-Roles_Initial`)** | Separate **Sign-in Role** (decides which screens open) from **Named Responsibilities** (decides who approves: 7 tenant-wide + 5 per-company) and **Data Grants** (decides which data/products are visible within `TenantId`). Enforced server-side in Spring Boot. |
| **Universal Governance Rules** | **Maker ≠ Checker** (except Anvizent Services direct tenants & trusted-partner auto-approve); **AI Agent (`Agentic Admin`) NEVER approves**; **Higher levels never inherit lower portals** (support access is off until Tenant switches it on); **Delegations require an end date** and cover only the giver's own authority; **No role escalation**. |
| **Pickers over Raw IDs** | Never ask users to type `partner_id`, `tenant_id`, `data_product_id`, `email`, or `column_name` when a server list exists — use searchable selects or inline row actions. |
| **Table Toolbar** | Every `DataTable` gets search, relevant status/type filters, `Reload`, pagination (no dead-end `"Showing first N of M"`), and CSV export on reporting/audit tables. |
| **Inline Row Actions + Drawers** | Replace stacked "pick an ID from a dropdown in card #5 below" forms with inline row actions (`View`, `Edit`, `Revoke`, `Deactivate`) opening a clean slide-over drawer or modal. |
| **Tabbed Workspaces** | Any screen with >2 workflows uses top tabs (e.g., `Overview | Pending Approvals | History`) instead of vertical form walls. |
| **Unified Approvals** | Route all maker-checker approvals through the central approval/inbox queue with deep-links to the entity detail view. |
| **Confirmation & Error Hygiene** | Every destructive/irreversible action requires a confirmation dialog; never swallow initial load errors silently; always display `stored.error`. |
| **Clean Copy** | Zero internal module codes (`M04`/`M30`/`M31`), zero spec IDs (`D44`), zero developer names, and human labels for all enums (`semi_annual` → `Semi-annual`, `data_product` → `Data product`). |
