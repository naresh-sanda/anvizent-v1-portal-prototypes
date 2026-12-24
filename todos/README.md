# Anvizent Intelligent Platform V1 — Master Implementation To-Do Board

Clean, assignable checklists organized by **Portal + Owning Java Spring Boot Service(s)** so work can be executed sequentially or split across multiple developers in parallel without overlapping ownership.

## Task Packs (Assignable Units)

| # | Track | Frontend Package(s) | Backend Service(s) & DB | Checklist |
|---|---|---|---|---|
| **01** | **Shared Foundation** | `anvizent-ui-common`, `anvizent-client-portal` (shell) | `anvizent-auth-service`, `anvizent-schema-library`, `anvizent-platform-deployment` | [`01-shared-foundation-todo.md`](01-shared-foundation-todo.md) |
| **02** | **Super Admin** (`PLATFORM`) | `anvizent-admin-console` (`src/portals/superadmin`) | `anvizent-admin-services` (`anvizent_master_v1`) | [`02-super-admin-todo.md`](02-super-admin-todo.md) |
| **03** | **Partner Admin** (`PARTNER`) | `anvizent-admin-console` (`src/portals/partner`) | `anvizent-admin-services` (`anvizent_master_v1`) | [`03-partner-admin-todo.md`](03-partner-admin-todo.md) |
| **04** | **Client Admin** (`TENANT`) | `anvizent-client-admin-console` + Shared Inbox/Profile | `anvizent-client-admin-services` (`client_configdb_v1`) | [`04-client-admin-todo.md`](04-client-admin-todo.md) |
| **05** | **Data Studio** (`TENANT`) | `anvizent-data-studio-console` | `anvizent-data-services`, `anvizent-observability`, `anvizent-validator-alerts`, `anvizent-notifications` (`client_configdb_v1`) | [`05-data-studio-todo.md`](05-data-studio-todo.md) |
| **06** | **Insights** (`TENANT`) | `anvizent-insights-console` | `anvizent-insight-services` (`client_configdb_v1`) | [`06-insights-todo.md`](06-insights-todo.md) |

---

## Parallelization Guide (Sharing Across a Team)

1. **First (Unblocks Everyone):** Complete Track **01 (Shared Foundation)** — unified `TenantId` DTOs, reusable `TableToolbar` / `SlideOverDrawer` / `ConfirmModal` / `Tabs` components in `anvizent-ui-common`, and PostgreSQL `anvizent_master_v1` + `client_configdb_v1` local startup.
2. **Run in Parallel (Admin Track):**
   - Dev A → **02 Super Admin** (`src/portals/superadmin` + `com.anvizent.admin.{partner,user,configuration,governance,budgets,audit}`)
   - Dev B → **03 Partner Admin** (`src/portals/partner` + `com.anvizent.admin.partner` `/api/m32/*`)
3. **Run in Parallel (Client Track):**
   - Dev C → **04 Client Admin** (`anvizent-client-admin-console` + `anvizent-client-admin-services`)
   - Dev D → **05 Data Studio** (`anvizent-data-studio-console` + `anvizent-data-services` / `observability` / `validator-alerts` / `notifications`)
   - Dev E → **06 Insights** (`anvizent-insights-console` + `anvizent-insight-services`)

## Definition of Done (Every Task Item)
- [ ] V1-only writes (`Anvizent-Intelligent-Platform-AIP-` stays strictly read-only)
- [ ] Canonical **`TenantId`** used across UI forms, tables, and Java DTOs (no dual `ClientId` + `TenantId`)
- [ ] Server-side 3-axis RBAC enforced (**Sign-in Role** + **Named Responsibility** + **Data Grants**; Maker ≠ Checker; AI Agent never approves)
- [ ] Zero internal jargon (`M04`/`M23`/`M30`/`M31`/`D44` or raw `${secret:...}`) in UI copy
- [ ] Unit/integration tests green (`mvn test` + `npm test` + `tsc --noEmit`)
