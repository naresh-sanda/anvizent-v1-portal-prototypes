# Track 01 — Shared Foundation To-Do

**Packages:** `anvizent-ui-common` · `anvizent-schema-library` · `anvizent-auth-service` · `anvizent-platform-deployment`

---

## A. Shared UI Primitives (`anvizent-ui-common`)
- [ ] **UI-01** Add reusable `Tabs` component (top workspace tabs with badge counts)
- [ ] **UI-02** Add reusable `TableToolbar` (search input, status/type filter selects, `Reload` button, `Export CSV` slot, pagination controls)
- [ ] **UI-03** Add reusable `SlideOverDrawer` for Create / Edit / Detail views (replaces stacked vertical forms)
- [ ] **UI-04** Add reusable `ConfirmModal` (with optional required `Audit Reason / Ticket Number` input for destructive/irreversible actions)
- [ ] **UI-05** Add reusable `SearchableSelect` / `MultiSelect` pickers (replaces all raw ID text boxes: `Partner`, `TenantId`, `DataProduct`, `User`, `TimeZone`)
- [ ] **UI-06** Add shared `StatusBadge` component with standardized human-readable enum formatters (`semi_annual` → `Semi-annual`, `data_product` → `Data product`, `pending_anvizent_approval` → `Pending Approval`)
- [ ] **UI-07** Standardize shared Client Shell topbar across all 3 tenant consoles (`Inbox` count badge drawer + `My Profile` drawer holding personal language `/me/language` & self-service `Delegations`)
- [ ] **UI-08** Audit and remove all remaining internal module codes (`M04`, `M23`, `M30`, `M31`, `M32`, `D44`) from shared error & screen copy

## B. Shared Contracts & Canonical `TenantId` (`anvizent-schema-library`)
- [ ] **SCH-01** Define canonical Java DTOs / value objects in `anvizent-schema-library`: `TenantId`, `Scope` (`PLATFORM`, `PARTNER`, `TENANT`), `SignInRole`, `NamedResponsibility`, `ApiEnvelope<T>`, `PagedResponse<T>`, `ApiErrorResponse`
- [ ] **SCH-02** Add Java schema loader utility reading packaged `schemas/v1/*.json` and `schemas/data/option-catalog.csv` from classpath + unit tests

## C. Identity, Activation Links & Session (`anvizent-auth-service`)
- [ ] **AUTH-01** Connect `anvizent-auth-service` to PostgreSQL `anvizent_master_v1` (`auth` schema) in default profile while preserving `local` profile for offline dev
- [ ] **AUTH-02** Implement 72-hour one-time **Activation Link** generation, verification (`/api/auth/reset/check`), and first-password completion (`/api/auth/reset/complete`) for newly created Partner Admins & Tenant Admins
- [ ] **AUTH-03** Implement **Shown-Once Temporary Password** fallback + `must_change_password` enforcement (`/api/auth/change-password`)
- [ ] **AUTH-04** Support linked **Support User** sign-in gated by the tenant's active `Support Access` switch (closes `AIP-Roles_Initial` gap)
- [ ] **AUTH-05** Add Keycloak `anvizent` realm OIDC/JWT validation adapter behind feature/profile flag for production cutover

## D. Local & Docker Database Stack (`anvizent-platform-deployment`)
- [ ] **DEP-01** Verify `docker-compose.local.yml` brings up PostgreSQL 16.6 (`anvizent_master_v1` + `client_configdb_v1`), `auth-service:8082`, `admin-services:8080`, `admin-console`, `client-portal`, and `nginx:8088`
- [ ] **DEP-02** Verify Flyway migrations `V1`–`V5` execute cleanly against fresh `anvizent_master_v1` and add baseline migrations for `client_configdb_v1` (`ca_`, `ds_`, `in_` tables)
