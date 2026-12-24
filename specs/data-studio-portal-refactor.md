# Data Studio Console — Screen Refactor Specification

- **V1 Package:** `anvizent-data-studio-console/src/` (currently hosted inside `anvizent-client-portal`)
- **Current State:** 12 screens (2 of which — `connections` and `sizing` — are misplaced into the `Administer` nav group).
- **Target State:** 11 cohesive engineering & operations workspaces, **standardized on `TenantId`** (retiring `client_id` / raw `Anvizent_Company_Id` leakage in UI), absorbing data-engineering tools currently misplaced in Insights (`aggregates`, Mart Assistant) and Client Admin (`environments` release ops), with consistent tabs, refresh, search, and inline row actions.

---

## Workspace Boundary Corrections

| Screen / Feature | Action | Reason |
|---|---|---|
| `connections` | Keep in Data Studio; move nav group `Administer` → **`Configure` / `Operate`**; separate `AllowedServers` network allowlist to Client Admin Security | Engineers configure source connections; security admins own egress allowlists |
| `sizing` | Keep in Data Studio; move nav group `Administer` → **`Operate`** | Primary actors are Data Engineers, not Client Admins |
| `aggregates` | **Move IN** from `anvizent-insights-console` | Managing materialized aggregate tables, partitions, `base_table`, and internal company/source keys is Data Engineering |
| Mart Assistant (`AssistantCard`, `CompareCard`, `ReportCard`) | **Move IN** from `insights/discovery` | Raw mart draft authoring & measure comparison belong in Data Studio |
| `status` ↔ `graph` ↔ `lineage` ↔ `history` | Add direct cross-navigation links between object status, DAG nodes, column lineage, and run history | Eliminates dead-end operational investigation |

---

## CRUD, RBAC, Privileges & Assignments Matrix (`TENANT` Scope)

All Data Studio actions are scoped by signed-in `TenantId` and gated by `TENANT`-level engineering/steward privileges (enforced server-side in `anvizent-data-services` / `anvizent-validator-alerts` / `anvizent-observability`):

| Target Screen | CRUD Operations (C / R / U / D-Retire) | Privileges & Authorization | Assignments Covered |
|---|---|---|---|
| **Status Board** | **R** live status, freshness, failures, quality badges · **U** trigger `Run Now` / `Retry Failed Run` | `pipeline:read`, `pipeline:execute` | Pipelines / Objects ↔ Tenant (`TenantId`) |
| **Run History** | **R** filterable runs, details, runtime/price charts, CSV export · **U** retry failed run | `pipeline:read`, `pipeline:execute` | Runs ↔ Data Products / Objects |
| **Dependency Graph** | **R** interactive DAG & table view, node alerts · **U** close alert, re-run failed node | `lineage:read`, `alert:close`, `pipeline:execute` | Upstream/Downstream Object Dependencies |
| **Lineage** | **R** column search, upstream/downstream trail, visual diagram, CSV/JSON impact export *(read-only)* | `lineage:read` | Column ↔ Object Lineage |
| **Alerts** | **R** filterable alerts & delivery details, CSV export · **U** close/acknowledge alert (single & bulk) | `alert:read`, `alert:close` | Alerts ↔ Objects & Notification Channels |
| **Source Connections** | **C** create connection, test before save · **R** connections, discovered objects/schemas · **U** edit connection settings, rotate password, reconnect · **D** disconnect, delete connection (with confirm) | `connection:read`, `connection:manage` (egress `AllowedServers` gated by `tenant_security:manage` in Client Admin) | Connections ↔ Environments & Data Products |
| **Business Context** | **C** add fact, add note, seed import, AI draft · **R** areas, questions, facts, conflicts, history · **U** edit fact/note, confirm/reject draft, resolve conflict, toggle drafting · **D** delete/retire fact/note | `context:read`, `context:write`, `context:admin` (seed import & AI toggle) | Facts & Drafts ↔ Business Areas & Stewards |
| **Library** | **C** upload org document · **R** shared vendor library & org docs · **U** edit/replace document, set privacy class · **D** withdraw/delete org document (with confirm) | `library:read`, `library:write`, `privacy:classify` | Documents ↔ Software/Modules & Privacy Classes |
| **Sizing** | **C/U** request resize, rollback size · **R** product sizes, charts, apply log, history · **D** cancel/withdraw pending resize request | `sizing:read`, `sizing:request`, `sizing:approve` (if gated) | Compute Sizes ↔ Data Products |
| **Plan Versions** | **C** create version · **R** versions & history · **U** share, submit, approve, reject/return to draft, lock (with confirm) · **D** delete/archive draft | `plan:read`, `plan:write`, `plan:approve` (delegation-aware via `Inbox`), `plan:lock` | Plan Versions ↔ Data Products, Approvers & Delegates |
| **Data Quality** | **C** new rule, request waiver · **R** scores, blocked runs, rules, issues, history · **U** edit rule, move/assign issue, approve/reject rule/retirement/waiver · **D** retire rule, withdraw pending | `dq:read`, `dq:rule_manage`, `dq:issue_manage`, `dq:approve` (delegation-aware via `Inbox`) | Rules, Issues & Waivers ↔ Data Products & Owners |
| **Data Contracts** | **C** create contract, request waiver · **R** list, detail, 30-day health, breaches, explain, CSV export · **U** edit/new version contract · **D** retire contract, withdraw waiver | `contract:read`, `contract:manage`, `contract:waiver_request`, `contract:waiver_approve` (via `Inbox`) | Contracts & Clauses ↔ Data Products & Contract Owners |
| **Aggregates & Mart Studio** *(moved from Insights)* | **C** create/draft aggregate, mart draft · **R** aggregates, partitions, routing explain · **U** edit/propose version, compare measures · **D** retire aggregate, dismiss suggestion | `aggregate:read`, `aggregate:manage`, `mart:author` | Materialized Aggregates ↔ Base Tables & Products |

### Role-to-Menu Visibility (`TENANT` Scope — per `AIP-Roles_Initial`)

| Tenant Sign-in Role | Visible Sidebar Menus & Authority in Data Studio (+ Shared `Inbox` & `My Profile`) |
|---|---|
| **Engineer** | **Act** on `Sizing`, `Releases & Promotions (Environments)`, `Test Data`, `Streams & Applications`, `Aggregates & Mart Studio`, `Plan Versions`, `Allocations`, `Data Quality`, `Data Contracts`, `Business Context`, `Library`; **Read** on `Status Board`, `Run History`, `Dependency Graph`, `Lineage`, `Alerts`, `Backup`; **Named** on `Reconciliation`, `Period-End Adjustments`, `Consolidation`. *(No `Source Connections` — Client Admin manages connections per `AIP-Roles_Initial`!)* |
| **Client Admin** | **Act** on `Source Connections`, `Releases & Promotions (Environments)`, `Test Data`, `Streams & Applications`, `Aggregates`, `Data Contracts`, `Business Context`, `Library` *(withdraw/classify only)*; **Read** on `Status`, `History`, `Graph`, `Lineage`, `Alerts`, `Sizing`, `Plan Versions`, `Allocations`, `Data Quality`, `Consolidation`, `Backup`. |
| **Analyst** | **Act** on `Aggregates`, `Plan Versions`, `Allocations`, `Data Quality`, `Data Contracts`, `Business Context`, `Library`; **Read** on `Status`, `History`, `Graph`, `Lineage`, `Alerts`; **Named** on `Streams`, `Test Data`, `Reconciliation`, `Adjustments`, `Consolidation`. *(No `Sizing`, `Environments`, `Connections`, `Backup`.)* |
| **Business User** | **Act** on `Data Quality` *(waivers only, no rules)*, `Business Context`, `Library`; **Read** on `Status`, `History`, `Graph`, `Lineage`, `Alerts`, `Data Contracts`; **Named** on `Streams`, `Test Data`, `Reconciliation`, `Adjustments`, `Consolidation`. |
| **Agentic Admin** *(AI Agent)* | **Act** on `Data Contracts` *(draft only — NEVER approves)*; **Read** on `Status`, `History`, `Graph`, `Lineage`, `Alerts`, `Business Context`, `Library`. |
| **Viewer** | **Read-only** on `Status`, `History`, `Graph`, `Lineage`, `Alerts`, `Data Contracts`, `Business Context`, `Library`. |

---

## Screen-by-Screen Audit & Refactor Checklist

### 1. `status` — Status Board (`screens.tsx`)
- **Routes:** Shell `loadPage` (`config.pageUrl`)
- **Missing Required Options:**
  - Add **`Refresh`** button (currently loads only once on sign-in!).
  - Add search & filters (freshness, failed/blocked only, data product).
  - Add **`Run Now` / `Retry Failed Run`** action for authorized engineers.
  - Add Close button on `failure-reason` and `blocked-reason` cards, plus direct links from Alerts / Quality cells to `alerts`, `data-quality`, and `graph`.
- **Unwanted / Misplaced Options:**
  - Display friendly object/product names alongside or instead of raw `object_id` / `run_id`.

### 2. `history` — Run History (`screens.tsx`)
- **Routes:** Shell `loadPage` (`config.pageUrl`)
- **Missing Required Options:**
  - Add `Refresh`, search, object/status/date-range filters, pagination, and CSV export.
  - Add missing columns: **Status**, **Started At**, **Finished At**, **Row Count**, and **Error Summary**, plus a run-detail drawer and `Retry` action.
  - Replace unlabelled CSS `<div>` bars with a proper labeled dual-metric chart (Runtime + Price with dates/tooltips).
- **Duplicate / Overlapping Options:**
  - Deduplicate per-product run history charts with `sizing` by linking to a shared `RunHistoryChart` component.

### 3. `graph` — Dependency Graph (`graph.tsx`)
- **Routes:** Shell `loadPage` + `GET /alerts`, `/alerts/detail`, `POST /alerts/close`
- **Missing Required Options:**
  - Node search/highlight for large DAGs, pan/drag & minimap, `Refresh` button.
  - Quick links in `NodeDetail` to open that object's **Column Lineage (`lineage`)**, **Run History (`history`)**, or **Re-run** on failure.

### 4. `lineage` — Lineage (`lineage.tsx`)
- **Routes:** `GET /lineage`, `GET /lineage/trail`
- **Missing Required Options:**
  - Add `Clear Filters`, `Refresh`, pagination for cut column lists, Close trail button, impact-report export (CSV/JSON), and an optional interactive visual graph view alongside the nested list.
  - Cross-link objects to `graph`.

### 5. `alerts` — Alerts (`alerts.tsx`)
- **Routes:** `GET /alerts`, `/alerts/detail`, `POST /alerts/close`
- **Missing Required Options:**
  - Native date pickers (`from`, `to`), searchable object dropdown (replace free-text), free-text message search, bulk close/acknowledge, CSV export, and a direct link to **Alert Settings** (`alert-settings`).

### 6. `connections` — Source Connections (`connections.tsx`, `allowedServers.tsx`)
- **Routes:** `GET/POST /connections*` (9 routes)
- **Missing Required Options:**
  - Add **Edit connection settings** (host, port, schema, etc.) and **Delete connection** (currently only Disconnect/Reconnect exist).
  - Add **Test Connection before saving** inside the create/edit modal.
  - Add search/filter on connections and discovered tables/APIs.
  - **Fix hardcoded connector filter (`connections.tsx:159`):** `FIELD_TIPS` hardcodes only `postgres`, `sftp`, `http_api`, silently hiding fields for any other server-advertised connector! Render fields dynamically from server schema with fallback labels/help.
- **Unwanted / Misplaced Options:**
  - Move out of `Administer` nav group into Data Studio (`Configure`); move `AllowedServers` egress allowlist to Client Admin Security settings.

### 7. `context` — Business Context (`context.tsx`)
- **Routes:** `GET/POST /context*` (7 routes)
- **Missing Required Options:**
  - Add search/filter across facts, questions, and history; **Edit** and **Delete/Retire** actions on existing facts and notes; interactive **Resolve Conflict** action on the conflicts list.
  - **Fix hardcoded slot filter (`context.tsx:162`):** `VALUE_TIPS` silently drops any new server-defined context slots! Render all server slots dynamically.
- **Unwanted / Misplaced Options:**
  - Move `SeedImport` (JSON seed upload) and admin AI-drafting toggle into a collapsible `Admin Setup` drawer instead of cluttering the top of the business context screen.

### 8. `library` — Library (`library.tsx`)
- **Routes:** `GET/POST /library*` (6 routes)
- **Missing Required Options:**
  - Split into 2 tabs: **`Shared Vendor Library`** · **`Organization Documents`**.
  - Add free-text search in both tabs, filters on Own Documents (software, privacy class, author), **Edit/Replace document** (instead of withdraw + re-upload), and pagination.
- **Unwanted / Misplaced Options:**
  - Remove single-option `uploadKind` dropdown (`library.tsx:289`); tuck raw `contentHash` into an expandable technical metadata section.

### 9. `sizing` — Sizing (`sizing.tsx`)
- **Routes:** `GET /sizing`, `POST /sizing/request`, `POST /sizing/rollback`
- **Missing Required Options:**
  - Move nav group from `Administer` → Data Studio **`Operate`**.
  - Add `Refresh`, product/date search & filters, pagination, confirmation modals before **Request Resize** and **Rollback**, and **Cancel/Withdraw** pending resize request.
- **Duplicate / Overlapping Options:**
  - Share run-history chart component with `history`; link budget hints to `budget`.

### 10. `plan-versions` — Plan Versions (`plans.tsx`)
- **Routes:** `GET /plans`, `POST /plans/create`, `/share`, `/submit`, `/approve`, `/lock`
- **Missing Required Options:**
  - Replace 4 separate dropdown `MoveCard`s (`Share`, `Submit`, `Approve`, `Lock`) with **inline row actions** on each version row!
  - Add **Reject / Return to Draft**, **Delete / Archive Draft**, confirmation modal before **Lock**, search/filter, and pickers for `dimension`, `hierarchy`, `level`, and `subject` (currently raw text inputs).
  - Route `Approve` through `inbox` (keeping `ActingForPicker` delegation support).

### 11. `data-quality` — Data Quality (`quality.tsx`)
- **Routes:** `GET /quality`, 10 `POST /quality/*` routes
- **Missing Required Options:**
  - **Break 16 vertically stacked cards into 4 tabs**: `Scores & Blocked Runs` · `Rule Library` · `Issue Queue` · `Waivers & History`.
  - Replace 10 dropdown-driven action cards with **inline row actions** (`Edit`, `Retire`, `Move Issue`, `Request Waiver`) + modal/drawer forms.
  - Add **Reject** action for pending rules, retirements, and waivers (currently only Approve or maker Withdraw); add search, filters, `Refresh`, and pagination.
- **Duplicate / Overlapping Options:**
  - Align approval workflow with `data-contracts` (route rule/waiver approvals through `inbox`) and cross-link Quality Rules ↔ Contract Clauses.

### 12. `data-contracts` — Data Contracts (`dataContracts.tsx`)
- **Routes:** `GET /data-contracts`, `/contract`, `POST /waiver`, `/explain`
- **Missing Required Options:**
  - Keep the clean master-detail pattern, and add **Create / Edit / Version / Retire Contract** CRUD, **Withdraw Waiver**, native date picker for `endDate`, search/filter on contracts/breaches/waivers, `Refresh`, and CSV export.
- **Duplicate / Overlapping Options:**
  - Link contract breaches & waivers cleanly with `data-quality` issues & waivers.
