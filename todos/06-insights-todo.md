# Track 06 — Insights Console & Services To-Do (`TENANT` Scope)

- **Frontend:** `anvizent-insights-console/src/`
- **Backend:** `anvizent-insight-services` (`com.anvizent.insight.*`, port `8084`, DB: `client_configdb_v1`)
- **Reference Spec:** [`../insights-portal-refactor.md`](../specs/insights-portal-refactor.md) · **Prototype:** [`../insights-prototype.html`](../prototypes/insights.html)

---

## Backend (`anvizent-insight-services`)
- [ ] **IN-BE-01** Enforce `TENANT`-scope RBAC & **Data Object Grants / Privacy Masking** across all 6 sign-in roles (`Client Admin`, `Engineer`, `Analyst`, `Business User`, `Agentic Admin`, `Viewer`):
  - Generated SQL returned **only** to `Engineer` and `Analyst`
  - `Answer Corrections` hidden for `Agentic Admin` & `Viewer`; `Business User` can flag; `Analyst` / `Engineer` propose & review catalog fixes
  - `Client Admin` reviews shared Discovery findings; `Agentic Admin` never approves
- [ ] **IN-BE-02** **Metrics**: Searchable certified catalog, detail view, interactive query execution (as-of date, dynamic filters, grant-filtered results), Power BI & CSV/Excel export, plus analyst/engineer metric drafting & certification submission (routed via Shared Inbox)
- [ ] **IN-BE-03** **Data Discovery**: Natural-language search, ranked candidates (wire date-role selection into query execution), **formatted structured Question Runner** returning real query results (not raw JSON request payload), usage stats (per-person gated to `Client Admin`), Saved/Shared Findings CRUD (moderation via Shared Inbox)
- [ ] **IN-BE-04** **Answer Corrections**: Recent Q&A answers lookup for flagging, flag/resend/withdraw own flag, structured metric/filter correction proposal (advanced raw SQL gated to `Engineer`/`Analyst`), catalog approval via Shared Inbox
- [ ] **IN-BE-05** **Marketplace**: Browse tenant data products, request access (`Viewer` and all human roles), Data Owner + Privacy Officer approval routing via Shared Inbox
- [ ] **IN-BE-06** MockMvc tests verifying grant filtering, PII masking, SQL hiding for `Business User`/`Viewer`, and `Agentic Admin` restrictions

## Frontend (`anvizent-insights-console`)
- [ ] **IN-UI-01** Remove engineering/admin tools moved out to Data Studio & Client Admin (`aggregates`, Mart Assistant raw YAML/JSON, CompareCard, ReportCard, ranking `WeightsCard`, inline `ReviewCard`)
- [ ] **IN-UI-02** **Metrics**: Add free-text search + domain/owner filters, native date picker, CSV/Excel + Power BI export, collapsible `"View SQL"` accordion (visible only to `Engineer`/`Analyst`), and `+ Create / Draft Metric` drawer
- [ ] **IN-UI-03** **Data Discovery**: Replace raw JSON `<pre>` in `QuestionCard` with formatted answer cards & tables, wire date-role selector, replace comma-separated inputs with metric/dimension pickers, add Edit/Delete on Findings, and add 1-click **`Flag Answer`** deep-link to `Answer Corrections`
- [ ] **IN-UI-04** **Answer Corrections**: Replace raw `answer_id` text box with recent-answers picker (plus prefill from Discovery), add search/filter/withdraw, and replace raw `sql` input with structured selectors (optional Advanced SQL toggle for `Engineer`/`Analyst`)
- [ ] **IN-UI-05** **Marketplace**: Add clean tenant data-product catalog + `Request Access` flow
- [ ] **IN-UI-06** Update Vitest suites + `tsc --noEmit` + `vite build`
