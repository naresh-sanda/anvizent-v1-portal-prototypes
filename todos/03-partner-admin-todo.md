# Track 03 — Partner Admin Portal & Services To-Do (`PARTNER` Scope)

- **Frontend:** `anvizent-admin-console/src/portals/partner/`
- **Backend:** `anvizent-admin-services` (`com.anvizent.admin.partner.*`, `/api/m32/*`, DB: `anvizent_master_v1`)
- **Reference Spec:** [`../partner-admin-portal-refactor.md`](../specs/partner-admin-portal-refactor.md) · **Prototype:** [`../partner-admin-prototype.html`](../prototypes/partner-admin.html)

---

## Backend (`anvizent-admin-services` — `PARTNER` Scope)
- [ ] **PA-BE-01** Enforce `PARTNER` tenant-isolation & role rules: `Partner Admin` (Standard vs `Anvizent Services`), `Custom Partner Role` (no escalation, never Licences / Direct Tenant / Cert Submit / Partner Admin creation), `Partner Developer` (0 portal screens)
- [ ] **PA-BE-02** `GET /api/m32/me/screens` returning exact allowed workspaces + capabilities (`isServicesPartner`, `canSetComputeRate`, `canSubmitConnector`)
- [ ] **PA-BE-03** Managed Tenants (`GET /api/m32/clients` using `TenantId`) + Unified Onboarding (`POST /api/m32/tenants/onboard` routing to immediate approval for `Anvizent Services` or Super Admin approval queue for standard partners, provisioning initial `Client Admin` + 72h activation link)
- [ ] **PA-BE-04** Partner Users & Custom Roles CRUD (create/edit/delete custom roles, add/edit/suspend partner users, reset/invite links, Tenant Admins list + resend activation / temp password / remove)
- [ ] **PA-BE-05** Support Assignments CRUD (link/reassign/unlink partner users & `Partner Developer`s to Tenant support accounts)
- [ ] **PA-BE-06** Partner Pricing, Margin Preview & Compute Rates CRUD (contracts with percentage discounts, billing period requests + cancel, partner compute rates + reset to default)
- [ ] **PA-BE-07** Tenant Budgets CRUD (set budget/alert/pause thresholds, lift pause, manual pause, alert timestamps)
- [ ] **PA-BE-08** Connector & Library Studio CRUD (connectors draft/edit/delete/spec/field-map/checks/submit/withdraw/new-version, shared library search+pagination, suggestions create/cancel)
- [ ] **PA-BE-09** White-Label Branding CRUD (logo, hex color, subdomain, reset) & Multi-Provider SAML/OIDC SSO CRUD (server-side cert handling — no `${secret:...}`, test SSO) + Licences read & renewal request
- [ ] **PA-BE-10** MockMvc tests covering `PARTNER` isolation, `Anvizent Services` direct flow, and `Custom Partner Role` restrictions

## Frontend (`anvizent-admin-console/src/portals/partner`)
- [ ] **PA-UI-01** Consolidate sidebar from 11 → **9 workspaces**, remove dead `/studio/library/suggestion` route, filter menus dynamically by `Partner Admin` / `Anvizent Services` / `Custom Partner Role` / `Partner Developer` (0-screen notice)
- [ ] **PA-UI-02** **Clients**: Search/filter/reload table using `TenantId` + quick links to Budget, Pricing, Licence, Support; close button on failure card
- [ ] **PA-UI-03** **Onboarding & Requests**: Merge duplicate 7-field `direct-clients` & `requests` forms into one **+ Onboard Tenant** drawer using single canonical **`TenantId`** + Initial Tenant Admin + 72h Activation Link; add Reload, Cancel pending, and Sub-Partners tab
- [ ] **PA-UI-04** **Users & Roles** (3 tabs, tables first): `Partner Users` (`+ Add Partner User` drawer, inline Edit Role / Reset / Suspend), `Partner Roles & Privileges` (Edit/Delete custom roles), `Tenant Admins` (moved from Requests)
- [ ] **PA-UI-05** **Support Assignments** (moved from Settings → People): Dropdown pickers for Partner User & Tenant (`TenantId`) + confirm modal on Unlink
- [ ] **PA-UI-06** **Pricing & Compute Rates** (2 tabs, renamed from "Prices to the level below"): Click-to-edit rows, percentage discount input, reset compute rate; **Client Budgets**: human billing period labels (`Semi-annual`), contextual `Lift Pause` row button
- [ ] **PA-UI-07** **Connector & Library Studio** (3 tabs): Structured stream-row builder (replace raw 5-token textarea), delete draft, remove duplicate `ReadRulesView` and dev-status `runnerNote`
- [ ] **PA-UI-08** **Branding & Sign-In** (2 tabs): Live brand preview + color picker + reset; pre-fill SSO fields + multi-provider SAML/OIDC + Test SSO; remove raw `${secret:...}` and `M04` copy
- [ ] **PA-UI-09** **Licences**: Search, sort by `Days left`, `Needs attention` filter, and `Request Renewal` action
- [ ] **PA-UI-10** Update Vitest suites + `tsc --noEmit` + `vite build`
