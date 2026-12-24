# Track 04 — Client Admin Console & Services To-Do (`TENANT` Scope)

- **Frontend:** `anvizent-client-admin-console/src/` + `anvizent-client-portal` (Shared Inbox & Profile Shell)
- **Backend:** `anvizent-client-admin-services` (`com.anvizent.clientadmin.*`, port `8089`, DB: `client_configdb_v1`)
- **Reference Spec:** [`../client-admin-portal-refactor.md`](../specs/client-admin-portal-refactor.md) · **Prototype:** [`../client-admin-prototype.html`](../prototypes/client-admin.html)

---

## Backend (`anvizent-client-admin-services`)
- [ ] **CA-BE-01** Enforce `TENANT`-scope 3-axis RBAC (`Client Admin`, `Engineer`, `Analyst`, `Business User`, `Agentic Admin`, `Viewer`, Custom Roles + 7 Tenant-wide & 5 Per-Company Named Responsibilities; `Agentic Admin` can NEVER approve; `Client Admin` blocked from `Column Privacy` and cannot receive delegations)
- [ ] **CA-BE-02** Users, Custom Roles, Named Responsibilities (with 2nd Client Admin approval for `Finance Controller`, `May Adjust`, and self-naming), and Data Object Grants CRUD
- [ ] **CA-BE-03** **Shared Workflow Inbox** (`/api/m21/inbox/*`) unifying all maker-checker approvals across Options, Privacy, Column Privacy, Retention, Languages, Environments, Plan Versions, Data Quality, Data Contracts, and Discovery Findings
- [ ] **CA-BE-04** **My Profile** (`/me/language`) & **Delegations** CRUD (end-date mandatory, scoped to giver's own authority, admin max-days limit & revoke)
- [ ] **CA-BE-05** Support Access switch (enable/disable with mandatory audit note + optional auto-expiry + history), Partner Relationships (active list, request, agree/decline, unlink), Platform Budget & Spend, Licence upload/usage-file
- [ ] **CA-BE-06** Alert Settings (checks, thresholds, channels, recipients, Send Test Alert) + Options & Packs (typed schema metadata, single history endpoint, pack apply)
- [ ] **CA-BE-07** Privacy Settings (`Client Admin`) & Column Privacy (`Analyst` / `Business User`, 2nd peer approval, change history, purposes CRUD, restricted grants)
- [ ] **CA-BE-08** Retention CRUD — including the 2 missing routes (`POST /retention/class`, `POST /retention/withdraw`), policy edit/delete, legal holds, purge/thinning/restore & certificate download
- [ ] **CA-BE-09** Languages CRUD (enabled languages/locales, reviewer assignment, translations, approved glossary list, XLSX template/upload, engineering views)
- [ ] **CA-BE-10** Environments & Cost CRUD — wire all 11 previously unwired `/environments/*` routes (inventory, rename, retire, cost, diff, real-values/export policies, retired DB removal)
- [ ] **CA-BE-11** MockMvc & repository tests verifying `TenantId` isolation, 2nd-admin rules, and `Agentic Admin` approval block

## Frontend (`anvizent-client-admin-console` + `anvizent-client-portal` Shell)
- [ ] **CA-UI-01** Move **Inbox** and **My Profile (My Language + Delegations)** into the shared Client Portal topbar shell (available to all signed-in roles)
- [ ] **CA-UI-02** **Users, Roles & Responsibilities** (4 tabs): Tenant Users (inline Edit/Activate/Suspend), Custom Roles (grouped 30-screen checkboxes), Named Responsibilities (7 tenant-wide + 5 per-company with 2nd-admin badges), Data Object Grants (human enum labels + inline Revoke)
- [ ] **CA-UI-03** **Support Access** (merge `support-list` + `support-now`, inline toggle, drop `support-saved`), **Partner Relationships** (show active partners + inline Agree/Decline/Unlink), **Platform Budget & Spend** (spend progress bar + pre-filled form)
- [ ] **CA-UI-04** **Privacy Settings** (`Client Admin` only, 4 tabs) & **Column Privacy** (`Analyst` / `Business User` only, inline row `Change Class` + bulk classify + history)
- [ ] **CA-UI-05** **Retention** (refactor 25 cards → **6 tabs**, add Data Class CRUD + Withdraw + `ConfirmModal` on Purge/Thinning Run)
- [ ] **CA-UI-06** **Languages** (refactor 24 cards → **5 tabs**, move `MyLanguageCard` to header dropdown, add approved glossary table & inline row actions)
- [ ] **CA-UI-07** **Environments & Cost** (inventory, cost, masking/export policies, retired DB removal — release/promote/rollback moved to Data Studio), **Alert Settings** (+ Test Alert + timezone/product pickers), **Options & Packs** (typed inputs + fix duplicate `/history` call), **Licence** (month picker + hide offline download when online)
- [ ] **CA-UI-08** Update Vitest suites + `tsc --noEmit` + `vite build`
