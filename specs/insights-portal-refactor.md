# Insights Console — Screen Refactor Specification

- **V1 Package:** `anvizent-insights-console/src/` (currently hosted inside `anvizent-client-portal`)
- **Current State:** 4 screens (`metrics`, `aggregates`, `discovery`, `answer-corrections`), all in the `Analyze` nav group.
- **Target State:** 3 crisp, business-friendly analytics & AI-insights workspaces (`Metrics`, `Data Discovery`, `Answer Corrections`) **scoped by unified `TenantId`** (no raw `client_id` or `Anvizent_Company_Id` fields), with engineering/admin clutter moved out to Data Studio and Client Admin.

---

## Workspace Boundary Corrections

| Screen / Feature | Current Location | Target Location | Reason |
|---|---|---|---|
| `aggregates` | Insights Console | **Move OUT → Data Studio Console** | Materialized aggregate tables, partitions, `base_table`, and `Anvizent_Company_Id` / `Anvizent_Data_Source_Id` are data-engineering performance tuning, not business insights |
| Mart Assistant (`AssistantCard`, `CompareCard`, `ReportCard`) | Inside `discovery` | **Move OUT → Data Studio Console** | Raw YAML/JSON mart drafting (`rows=8` textarea) is an engineering authoring tool |
| Ranking `WeightsCard` & Finding `ReviewCard` | Inside `discovery` | **Move `WeightsCard` → Client Admin Options; route `ReviewCard` → `Inbox`** | Algorithm tuning & moderation should not sit inside the business discovery screen |

---

## CRUD, RBAC, Privileges & Assignments Matrix (`TENANT` Scope)

All Insights actions are scoped by signed-in `TenantId`, filtered by the user's **Data Object Grants** and **Privacy / Restricted Product permissions**, and gated server-side in `anvizent-insight-services`:

| Target Screen | CRUD Operations (C / R / U / D-Retire) | Privileges & Authorization | Assignments Covered |
|---|---|---|---|
| **Metrics** | **C** create/draft metric *(analysts/engineers)* · **R** searchable catalog, detail, interactive query, Power BI & CSV/Excel export · **U** edit draft/revise version, submit for certification · **D** deprecate/retire metric | `metric:read` (respects object grants & privacy), `metric:author`, `metric:certify` (via `Inbox`); raw SQL accordion gated by `metric:view_sql` | Certified Metrics ↔ Data Products, Business Owners & Stewards |
| **Data Discovery** | **C** save finding, run structured question · **R** NL search, ranked candidates, formatted query results, usage stats, findings · **U** edit finding, share finding · **D** delete own finding | `discovery:read`, `discovery:finding_write`, `discovery:usage_admin` (per-person usage); finding moderation routed to `Inbox` (`discovery:moderate`); ranking weights moved to Client Admin (`options:manage`) | Saved/Shared Findings ↔ Author, Target Objects & Reviewers |
| **Answer Corrections** | **C** flag answer, propose catalog/metric correction · **R** my flagged answers & review queue · **U** resend waiting flag, approve/reject proposal (via `Inbox`), trigger metric draft · **D** withdraw/cancel own flagged correction | `correction:flag` (all users), `correction:propose` (analysts/engineers), `correction:approve` (via `Inbox`); advanced raw SQL gated by `correction:edit_sql` | Corrections ↔ Flagging User, Assigned Analyst/Steward & Metric/Answer Entry |

### Role-to-Menu Visibility (`TENANT` Scope — per `AIP-Roles_Initial`)

| Tenant Sign-in Role | `Metrics` | `Data Discovery` | `Answer Corrections` | `Marketplace` |
|---|---|---|---|---|
| **Client Admin** | **Read** *(metrics drafted via Decisions)* | **Act** *(reviews shared findings)* | **Read** | **Act** |
| **Engineer** | **Read** *(SQL visible)* | **Act** *(SQL visible)* | **Act** *(propose/review catalog)* | **Act** |
| **Analyst** | **Read** *(SQL visible)* | **Act** *(SQL visible)* | **Act** *(propose/review catalog)* | **Act** |
| **Business User** | **Read** *(SQL hidden)* | **Read** *(SQL hidden)* | **Act** *(flag wrong answers)* | **Act** |
| **Agentic Admin** *(AI Agent)* | **Read** | **Read** | **—** *(hidden)* | **—** *(drafts listings via tools only)* |
| **Viewer** | **Read** *(SQL hidden)* | **Read** *(SQL hidden)* | **—** *(hidden)* | **Act** *(request access only)* |

---

## Screen-by-Screen Audit & Refactor Checklist

### 1. `metrics` — Metrics (`metrics.tsx`)
- **Routes:** `GET /metrics`, `GET /metrics/metric`, `POST /metrics/value`, `POST /metrics/powerbi`
- **Missing Required Options:**
  - Add **free-text search** and domain/owner filters to the metric catalog (currently only a status dropdown).
  - Add **Create / Edit / Draft New Version** UI for analysts & engineers (currently read-only catalog + query, while metric drafting is awkwardly buried inside `answer-corrections`!).
  - Add **CSV / Excel export** of queried metric values (currently only Power BI definition export exists).
  - Replace raw `day` text input in `GetValue` with a native date picker; add `Refresh` and pagination.
- **Unwanted / Misplaced Options:**
  - Gate or collapse the raw generated SQL (`<pre data-testid="metrics-answer-sql">`, `metrics.tsx:262`) behind an expandable `"View SQL"` accordion (and hide for non-technical viewer roles).
- **Duplicate / Overlapping Options:**
  - Share query builder with `discovery` (`QuestionCard`) so users don't have two disconnected ways to query metrics.

### 2. `aggregates` — Aggregates (`aggregates.tsx` → Move to Data Studio)
- **Routes:** `GET /aggregates`, `/aggregate`, `POST /propose`, `/suggestion/draft`, `/suggestion/dismiss`, `/explain`
- **Refactor Notes (when moved to Data Studio):**
  - Replace separate dropdown cards with **inline row actions** on `aggregates-table` (`Inspect`, `Propose Version`, `Retire`) and `aggregates-suggestions-table` (`Draft Aggregate`, `Dismiss`).
  - Add search, filters, `Refresh`, and Create-from-scratch / Edit controls.
  - Replace raw `concept_code` text input in `Explain` with a searchable **Metric** dropdown; hide raw `Anvizent_Company_Id` / `Anvizent_Data_Source_Id` inputs behind auto-populated context defaults.

### 3. `discovery` — Data Discovery (`discovery.tsx`)
- **Routes:** `GET /discovery`, `POST /discovery/search`, `/question`, `/usage`, `/weights`, `/draft/review`, `/draft/hand-off`, `/measure/compare`, `/report/check`, `/finding`, `/finding/share`, `/finding/review`
- **Missing Required Options:**
  - **Execute and render actual formatted answers** in `QuestionCard` instead of printing raw JSON (`<pre>{JSON.stringify(found.request, null, 2)}</pre>` at `discovery.tsx:243`)!
  - **Wire the `Candidate` date-role selector** (`discovery.tsx:161`) so selecting a date role actually affects search/preview/query (currently local state that does nothing).
  - Replace comma-separated raw text inputs (`metrics`, `group_by`, `filters`, `about`) with multi-select pickers backed by the metric & catalog metadata.
  - Add **Edit & Delete** on saved findings, search/filter on findings & usage tables, and a **"Flag this answer"** button linking directly to `answer-corrections` with `answer_id` pre-filled!
- **Unwanted / Misplaced Options:**
  - Move `AssistantCard` (raw YAML/JSON draft textarea), `CompareCard`, and `ReportCard` to **Data Studio**.
  - Move admin `WeightsCard` to **Client Admin → Options** and route finding moderation (`ReviewCard`) to **`Inbox`**.

### 4. `answer-corrections` — Answer Corrections (`answerCorrections.tsx`)
- **Routes:** `GET /answer-corrections`, `POST /flag`, `/send-again`, `/propose`, `/approve`, `/reject`, `/draft`
- **Missing Required Options:**
  - Replace raw free-text `answer_id` in `FlagForm` with a **recent Q&A answers picker** (plus deep-link prefill from `discovery` / AI chat).
  - Add search, status/kind filters, pagination, `Refresh`, and **Withdraw/Cancel** for a user's own flagged correction.
- **Unwanted / Misplaced Options:**
  - Replace raw `sql` and raw filter-string text inputs in `ChangeCard` (`answerCorrections.tsx:189`) with structured metric/filter selectors (keeping raw SQL behind an optional "Advanced SQL" toggle for engineers).
  - Replace raw 20,000-char `rows` text input in `FlagForm` with an optional structured sample/attachment input.
- **Duplicate / Overlapping Options:**
  - Route catalog `Approve`/`Reject` decisions through **`Inbox`**; cross-link `DraftCard` to `metrics` once metric drafting lives in `metrics`.
