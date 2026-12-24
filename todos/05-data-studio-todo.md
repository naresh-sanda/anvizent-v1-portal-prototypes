# Track 05 — Data Studio Console & Services To-Do (`TENANT` Scope)

- **Frontend:** `anvizent-data-studio-console/src/`
- **Backend:** `anvizent-data-services` (`:8083`) · `anvizent-observability` (`:8085`) · `anvizent-validator-alerts` (`:8086`) · `anvizent-notifications` (`:8087`) — DB: `client_configdb_v1`
- **Reference Spec:** [`../data-studio-portal-refactor.md`](../specs/data-studio-portal-refactor.md) · **Prototype:** [`../data-studio-prototype.html`](../prototypes/data-studio.html)

---

## Backend (`anvizent-data-services`, `observability`, `validator-alerts`, `notifications`)
- [ ] **DS-BE-01** Enforce `TENANT`-scope RBAC across all 6 roles (`Engineer`, `Client Admin`, `Analyst`, `Business User`, `Agentic Admin`, `Viewer`): `Source Connections` → `Client Admin`; `Sizing` → `Engineer` act / `Client Admin` read; `Data Quality` → `Business User` waivers only; `Data Contracts` → `Agentic Admin` draft only
- [ ] **DS-BE-02** `anvizent-observability`: Live Status Board endpoint (refreshable), Run History (status, start/end, row count, duration, price, error, pagination, CSV export), and Run Now / Retry trigger hook
- [ ] **DS-BE-03** `anvizent-notifications`: Alerts list/detail/bulk-close/CSV export (close gated by `alert:close` / Alert Settings privilege)
- [ ] **DS-BE-04** `anvizent-data-services` — **Connections**: Full CRUD (dynamic connector schema fields, test-before-save, edit settings, rotate secret, disconnect/reconnect, delete) + egress `AllowedServers` gated by `Client Admin`
- [ ] **DS-BE-05** `anvizent-data-services` — **Graph, Lineage, Sizing & Releases**: Dependency graph, column lineage trail + CSV/JSON impact export, Sizing request/cancel/rollback, and `Releases & Promotions` (create release, promote, complete promote, rollback, hotfix, test-data refresh, connection bindings)
- [ ] **DS-BE-06** `anvizent-data-services` — **Aggregates & Mart Studio** (moved from Insights): Aggregates CRUD, partitions, routing explain, suggestion draft/dismiss, Mart Assistant draft review/hand-off, measure compare
- [ ] **DS-BE-07** `anvizent-data-services` — **Context, Library & Plan Versions**: Dynamic context slots + edit/delete fact/note + conflict resolution; Library search + edit/replace org docs; Plan Versions CRUD + share/submit/approve/reject/lock/archive (routed via Shared Inbox)
- [ ] **DS-BE-08** `anvizent-validator-alerts` — **Data Quality & Data Contracts**: Quality scores, blocked runs, rules CRUD + reject/retire, issues, waivers (routed via Shared Inbox); Data Contracts full CRUD (create/edit/version/retire), 30-day health, breach explain, waiver request/withdraw
- [ ] **DS-BE-09** **Wave 2 (Feature-Flagged):** `Allocations`, `Consolidation`, `Reconciliation Workbench`, `Period-End Adjustments`, `Streams & Applications`, `Test Data`, `Backup & DR` (enforce Named Responsibilities & role checks on the 6 option-owner modules flagged in `AIP-Roles_Initial`)

## Frontend (`anvizent-data-studio-console`)
- [ ] **DS-UI-01** Fix workspace/nav-group boundaries: move `connections` & `sizing` out of `Administer` into Data Studio (`Configure` / `Operate`); move `aggregates` & Mart Assistant in from Insights; add `Releases & Promotions` under `Configure`
- [ ] **DS-UI-02** **Status Board**, **Run History**, **Dependency Graph**, **Lineage**: Add `Refresh`, search/filters, `Run Now / Retry`, labeled Runtime+Price charts, node search/pan on SVG DAG, and direct cross-links (`Status ↔ Graph ↔ Lineage ↔ History`)
- [ ] **DS-UI-03** **Alerts**: Date pickers, object picker, bulk close, CSV export, and link to `Alert Settings`
- [ ] **DS-UI-04** **Source Connections**: Render connector fields dynamically from server schema (remove hardcoded 3-connector `FIELD_TIPS` filter), add Test-before-Save, Edit, and Delete
- [ ] **DS-UI-05** **Data Quality** (refactor 16 cards → **4 tabs** with inline row actions + Reject) & **Data Contracts** (add Create/Edit/Version/Retire + Withdraw Waiver + date picker)
- [ ] **DS-UI-06** **Plan Versions** (inline Share/Submit/Approve/Reject/Lock/Archive row actions), **Sizing** (confirm modals + cancel pending), **Business Context** (dynamic slots + edit/delete + collapsible Admin Setup), **Library** (2 tabs + search + Edit/Replace)
- [ ] **DS-UI-07** **Aggregates & Mart Studio** (3 tabs, inline row actions, metric picker for Explain, auto-scoped `TenantId`)
- [ ] **DS-UI-08** Update Vitest suites + `tsc --noEmit` + `vite build`
