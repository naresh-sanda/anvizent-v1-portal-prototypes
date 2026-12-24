# Anvizent Intelligent Platform V1 — Interactive Portal Prototypes & Refactor Specs

Standalone **GitHub Pages–ready** simulator repository for reviewing, presenting, and sharing the refactored **Anvizent Intelligent Platform V1** portal screens, 3-axis RBAC role hierarchy (`AIP-Roles_Initial`), consolidated refactor specifications, and assignable implementation To-Do boards.

---

## Repository Structure

```text
anvizent-v1-portal-prototypes/
├── .github/workflows/pages.yml    # Auto-deploys to GitHub Pages on push to main
├── .nojekyll                      # Serves static HTML/assets cleanly on GitHub Pages
├── index.html                     # Interactive Prototype Hub (GitHub Pages entry point)
├── prototypes/                    # Standalone zero-dependency HTML simulators
│   ├── super-admin.html           # Super Admin Portal (PLATFORM scope)
│   ├── partner-admin.html         # Partner Admin Portal (PARTNER scope)
│   ├── client-admin.html          # Client Admin Console (TENANT scope)
│   ├── data-studio.html           # Data Studio Console (TENANT scope)
│   └── insights.html              # Insights Console (TENANT scope)
├── specs/                         # Consolidated per-portal screen refactor specifications
│   ├── README.md
│   ├── super-admin-portal-refactor.md
│   ├── partner-admin-portal-refactor.md
│   ├── client-admin-portal-refactor.md
│   ├── data-studio-portal-refactor.md
│   └── insights-portal-refactor.md
├── todos/                         # Assignable per-portal & per-service implementation checklists
│   ├── README.md
│   ├── 01-shared-foundation-todo.md
│   ├── 02-super-admin-todo.md
│   ├── 03-partner-admin-todo.md
│   ├── 04-client-admin-todo.md
│   ├── 05-data-studio-todo.md
│   └── 06-insights-todo.md
└── reference/
    └── AIP-Roles_Initial/         # Official role matrix HTML, infographic PNG, docx & xlsx
```

---

## Interactive Prototypes Included

| Portal | Scope | Simulator File | Spec | To-Do Pack |
|---|---|---|---|---|
| **Prototype Hub** | All Portals | [`index.html`](index.html) | [`specs/README.md`](specs/README.md) | [`todos/README.md`](todos/README.md) |
| **Super Admin Portal** | `PLATFORM` | [`prototypes/super-admin.html`](prototypes/super-admin.html) | [`specs/super-admin-portal-refactor.md`](specs/super-admin-portal-refactor.md) | [`todos/02-super-admin-todo.md`](todos/02-super-admin-todo.md) |
| **Partner Admin Portal** | `PARTNER` | [`prototypes/partner-admin.html`](prototypes/partner-admin.html) | [`specs/partner-admin-portal-refactor.md`](specs/partner-admin-portal-refactor.md) | [`todos/03-partner-admin-todo.md`](todos/03-partner-admin-todo.md) |
| **Client Admin Console** | `TENANT` | [`prototypes/client-admin.html`](prototypes/client-admin.html) | [`specs/client-admin-portal-refactor.md`](specs/client-admin-portal-refactor.md) | [`todos/04-client-admin-todo.md`](todos/04-client-admin-todo.md) |
| **Data Studio Console** | `TENANT` | [`prototypes/data-studio.html`](prototypes/data-studio.html) | [`specs/data-studio-portal-refactor.md`](specs/data-studio-portal-refactor.md) | [`todos/05-data-studio-todo.md`](todos/05-data-studio-todo.md) |
| **Insights Console** | `TENANT` | [`prototypes/insights.html`](prototypes/insights.html) | [`specs/insights-portal-refactor.md`](specs/insights-portal-refactor.md) | [`todos/06-insights-todo.md`](todos/06-insights-todo.md) |

---

## Publish to GitHub Pages (3 Steps)

1. **Create a new GitHub repository** (for example `Anvizent-Analytics/anvizent-v1-portal-prototypes`).
2. **Push this local repository to `main`:**
   ```powershell
   git -C "D:\CursorGroak-WS-Dec-2026\anvizent-v1-portal-prototypes" remote add origin https://github.com/<your-org>/anvizent-v1-portal-prototypes.git
   git -C "D:\CursorGroak-WS-Dec-2026\anvizent-v1-portal-prototypes" push -u origin main
   ```
3. **Enable GitHub Pages:**
   - Open your GitHub repo → **Settings → Pages**.
   - Under **Build and deployment → Source**, select **GitHub Actions**.
   - The included [`.github/workflows/pages.yml`](.github/workflows/pages.yml) will automatically deploy the site in ~30 seconds.
   - Share your live simulator URL: `https://<your-org>.github.io/anvizent-v1-portal-prototypes/`
