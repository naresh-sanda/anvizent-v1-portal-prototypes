# Track 02 — Super Admin Portal & Services To-Do (`PLATFORM` Scope)

- **Frontend:** `anvizent-admin-console/src/portals/superadmin/`
- **Backend:** `anvizent-admin-services` (`com.anvizent.admin.*`, port `8080`, DB: `anvizent_master_v1`)
- **Reference Spec:** [`../super-admin-portal-refactor.md`](../specs/super-admin-portal-refactor.md) · **Prototype:** [`../super-admin-prototype.html`](../prototypes/super-admin.html)

---

## Backend (`anvizent-admin-services`)
- [ ] **SA-BE-01** Implement `PLATFORM` RBAC guard (`Super Admin` vs named `Anvizent Reviewer`; reject self-approval on Library/Connector/4-Eyes Licence actions)
- [ ] **SA-BE-02** `partner` package: Full Partner CRUD (create partner + atomic initial `Partner Admin` provisioning + 72h activation link / shown-once temp password, resend activation, edit, suspend, default Services Partner flag, partner types CRUD, tenant–partner links CRUD, sub-partner auto-approve policy)
- [ ] **SA-BE-03** `user` + `authorization` packages: Platform Users CRUD (`Super Admin`, `Anvizent Staff`, `Anvizent On-call`, `Anvizent Security`), named `Anvizent Reviewer` assignment/revocation, and cross-partner `Partner Users` directory + support actions
- [ ] **SA-BE-04** `configuration` package: Price Book CRUD (including `valid_to` overlap check), Packages CRUD (with product list, market, problem, customer type), Compute defaults / per-tenant sizes / currency rates / partner rate permissions, Defaults Packs CRUD (with catalog validation), Email Service read/save/test/disable
- [ ] **SA-BE-05** `budgets` + `partner` packages: Contracts CRUD (percentage discounts, packages, billing period, archive), unified `/margin/list` (with CSV export), Tenant Budget read + audited reductions (using `TenantId`)
- [ ] **SA-BE-06** `licensing` (`m60`): Licences CRUD (issue, renew, change, re-download signed file, reissue enrolment token, 4-eyes revoke request & 2nd Super Admin decide, offline file multipart upload)
- [ ] **SA-BE-07** `governance` package: Central Approvals queue (list, detail, approve/reject, history), Library Review (curated queue, partner suggestions, rights, approved catalog unpublish, Vendor Graph review), Connector Certification (pending, detail, certify/reject, certified list, revoke)
- [ ] **SA-BE-08** `audit` package: Immutable Audit Log search, full JSON payload read, and CSV export
- [ ] **SA-BE-09** Integration tests (`@SpringBootTest` + MockMvc) covering all `PLATFORM` routes, 4-eyes rules, and non-reviewer 403 enforcement

## Frontend (`anvizent-admin-console/src/portals/superadmin`)
- [ ] **SA-UI-01** Consolidate sidebar navigation from 17 → **12 tabbed workspaces** and filter sidebar menus by `Super Admin` vs `Super Admin + Anvizent Reviewer` (`Connector Certification` hidden unless Reviewer)
- [ ] **SA-UI-02** **Partners** (4 tabs): Directory & Tree (with Primary Admin & Activation Status, `+ Create Partner` 2-section drawer + `Resend Activation`, Edit, Suspend), Partner Types CRUD, Tenant–Partner Links (pickers + unlink), Onboarding Policies (fix swallowed read error)
- [ ] **SA-UI-03** **Users & Roles** (3 tabs): Platform Users CRUD, Platform Roles & Reviewers, cross-partner Partner Users directory
- [ ] **SA-UI-04** **Pricing & Packages** (2 tabs): Add `Valid To` column, click-to-edit, expire, product/geo/currency pickers; Packages full columns + multi-select products; surface `stored.error`
- [ ] **SA-UI-05** **Contracts & Margin** (2 tabs): Single shared `/margin/list` fetch, rename `D44 formula` → `Formula-based pricing`, percentage discount input, add CSV export & click-through to contract
- [ ] **SA-UI-06** **Client Budgets**: Show current `TenantId` budget/spend before reducing, Tenant picker, confirmation modal
- [ ] **SA-UI-07** **Licences** (3 tabs): Active Licences (re-download + reissue token), 4-Eyes Approvals (confirm on revoke approve + Cancel on refuse), Offline File `<input type="file">` upload
- [ ] **SA-UI-08** **Approvals**, **Library Review** (4 tabs + Vendor Graph tab), **Connector Certification** (2 tabs), **Audit Log** (expandable full payload drawer + date pickers)
- [ ] **SA-UI-09** **User Support** (remove `Add Staff`, unify Client + Partner/Staff lookup, add email change & force sign-out) + **Compute, Packs & Email** (3 tabs, Option Catalog picker, clone pack version, remove `"needs Raj"` copy, add Disable Email)
- [ ] **SA-UI-10** Update Vitest suites + `tsc --noEmit` + `vite build`
