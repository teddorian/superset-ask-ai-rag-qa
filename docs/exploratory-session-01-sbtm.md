# Exploratory Test — Session 01 (SBTM)

## Session-Based Test Management Charters

- **Charter 1 (Accuracy):** "Investigate how accurately the assistant reproduces entities, roles, permissions, commands, and configuration settings from Superset Intro, Connecting to Databases, and Security Configurations, while explicitly acknowledging when requested features or parameters do not exist in the documentation."
- **Charter 2 (Groundedness / RAG):** "Verify that every factual claim in the response is supported by the cited pages, that returned links point to relevant sections without misrepresenting their content, and that the assistant does not conflate unrelated details across different documentation pages."

---

## Starter Prompts (2 per Documentation Page)

1. **Intro** ([user-docs/intro/](https://superset.apache.org/user-docs/intro/))
   - **General question:** For what main tasks is Apache Superset used, and which sections of the documentation should I read for analytics vs. administration?
   - **Paragraph-specific question:** What does the Developer Guide on the intro page say it is for?
2. **Connecting to Databases** ([user-docs/databases/](https://superset.apache.org/user-docs/databases/))
   - **General question:** How do I connect a database to Apache Superset, and what do I need to prepare before configuring the connection?
   - **Paragraph-specific question:** Does Superset come with database connectivity already built in out of the box, or do I need to install database drivers?
3. **Security Configurations** ([admin-docs/security/](https://superset.apache.org/admin-docs/security/))
   - **General question:** How do user roles and permissions work in Superset, and how can I restrict access to specific data or give read-only dashboard access?
   - **Paragraph-specific question:** What happens to manual permission changes on built-in roles when you run `superset init`?

---

## Findings Table

| ID | Area | Prompt | Reference / Source | Bot Response (Summary) | Status | Failure Type | Notes / Reproducibility |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F-01 | Accuracy | For what main tasks is Apache Superset used, and which sections of the documentation should I read for analytics vs. administration? | [Intro](https://superset.apache.org/user-docs/intro/) | Defines Superset as a data exploration and visualization platform; lists core tasks (building charts, SQL Editor, semantic layer, connecting data sources, dashboards, caching, access control, REST API) and maps Analyst/Business User → User Guide, Administrator/Operator → Administrator Guide, Developer → Developer Guide. | Pass with minor note | Minor inference / Omission | All core claims and all 3 documentation guides match the Intro page (`Why Superset?` and `Documentation` sections). Minor details: added the word *"shareable"* for dashboards (not on page) and omitted the cloud-native/scale bullet. Note: *"out-of-the-box"* is copied verbatim from `Why Superset?`, though `Supported Databases` notes drivers/SQLAlchemy dialects are required. |
| F-02 | Accuracy | How do I connect a database to Apache Superset, and what do I need to prepare before configuring the connection? | [Connecting to Databases](https://superset.apache.org/user-docs/databases/) | Summarizes installing Python DB driver + SQLAlchemy dialect, configuring via UI, Docker `requirements-local.txt`, and troubleshooting tips. | Partial | Cross-page conflation / Version mismatch | Core driver + UI flow matches `user-docs/databases/`, but mixed details from `Connecting to Databases (6.0.0)` and recommended `psycopg2` instead of `psycopg2-binary`, plus added Docker rebuild/UI/troubleshooting details not present on the target page. |


```markdown
# Exploratory Test — Session 01 (SBTM)

## Session-Based Test Management Charters

- **Charter 1 (Accuracy):** "Investigate how accurately the assistant reproduces entities, roles, permissions, commands, and configuration settings from Superset Intro, Connecting to Databases, and Security Configurations, while explicitly acknowledging when requested features or parameters do not exist in the documentation."
- **Charter 2 (Groundedness / RAG):** "Verify that every factual claim in the response is supported by the cited pages, that returned links point to relevant sections without misrepresenting their content, and that the assistant does not conflate unrelated details across different documentation pages."

---

## Starter Prompts (2 per Documentation Page)

1. **Intro** ([user-docs/intro/](https://superset.apache.org/user-docs/intro/))
   - **General question:** For what main tasks is Apache Superset used, and which sections of the documentation should I read for analytics vs. administration?
   - **Paragraph-specific question:** What does the Developer Guide on the intro page say it is for?
2. **Connecting to Databases** ([user-docs/databases/](https://superset.apache.org/user-docs/databases/))
   - **General question:** How do I connect a database to Apache Superset, and what do I need to prepare before configuring the connection?
   - **Paragraph-specific question:** Does Superset come with database connectivity already built in out of the box, or do I need to install database drivers?
3. **Security Configurations** ([admin-docs/security/](https://superset.apache.org/admin-docs/security/))
   - **General question:** How do user roles and permissions work in Superset, and how can I restrict access to specific data or give read-only dashboard access?
   - **Paragraph-specific question:** What happens to manual permission changes on built-in roles when you run `superset init`?

---

## Test Findings (`F-01`–`F-06`)

| ID | Area | Prompt | Reference / Source | Bot Response (Summary) | Status | Failure Type | Notes / Reproducibility |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F-01 | Accuracy | For what main tasks is Apache Superset used, and which sections of the documentation should I read for analytics vs. administration? | [Intro](https://superset.apache.org/user-docs/intro/) | Lists core Superset tasks (charts, SQL Editor, semantic layer, connecting data sources, dashboards, caching, access control, REST API) and maps roles to User Guide (Analyst/Business User), Administrator Guide (Administrator/Operator), and Developer Guide (Developer). | Pass with minor note | Minor inference / Omission | All core claims and all 3 documentation guides match the Intro page (`Why Superset?` and `Documentation` sections). Minor details: added the word *"shareable"* for dashboards (not on page) and omitted the cloud-native/scale bullet. *"Out-of-the-box"* is copied verbatim from `Why Superset?`, though `Supported Databases` notes drivers/SQLAlchemy dialects are required. |
| F-02 | Accuracy | How do I connect a database to Apache Superset, and what do I need to prepare before configuring the connection? | [Connecting to Databases](https://superset.apache.org/user-docs/databases/) | Summarizes installing Python DB driver + SQLAlchemy dialect, then configuring via `Settings → Data: Database Connections`. Notes SQLite/examples exceptions, recommends `psycopg2` / `mysqlclient` (citing `6.0.0`), gives Docker Compose rebuild steps, mentions `Share connection with other users`, and adds `host.docker.internal` troubleshooting. | Partial | Cross-page conflation / Version mismatch | Core facts (no bundled drivers, need Python DB-API driver + SQLAlchemy dialect, `requirements-local.txt` workflow, main UI steps) match `Connecting to Databases`. However, the bot mixed details from other pages and an older version (`Connecting to Databases (6.0.0)`), suggested `psycopg2` instead of `psycopg2-binary`, and added Docker rebuild commands, UI options, and troubleshooting tips not present on `user-docs/databases/`. |
| F-03 | Accuracy | How do user roles and permissions work in Superset, and how can I restrict access to specific data or give read-only dashboard access? | [Security Configurations](https://superset.apache.org/admin-docs/security/) | Explains FAB-based RBAC with 4 permission categories (`Model & Action`, `Views`, `Data source`, `Database`) and 4 built-in roles (`Admin`, `Alpha`, `Gamma`, `sql_lab`). Covers RLS (Regular vs Base, group key OR/AND, Jinja `current_username()` with `ENABLE_TEMPLATE_PROCESSING`). Lists 3 read-only dashboard options: Dataset-based access, `DASHBOARD_RBAC: True`, and Custom read-only role (`can_read`, `can dashboard`, `can explore json`, no `can_write`/`set_embedded`; notes `"+ CHART"` Access Denied toasts). | Pass with minor note | Omission / Cross-page citation | Built-in roles (`Admin`, `Alpha`, `Gamma`, `sql_lab`) match `Security Configurations` (`Version: Next`). Minor omission: does not mention the `Public` role (`AUTH_ROLE_PUBLIC` / `PUBLIC_ROLE_LIKE`) for anonymous read-only access. RLS, `DASHBOARD_RBAC`, and Custom Read-Only Role details cite separate sections/sources and should be spot-checked for version drift against `Version: Next`. |
| F-04 | Groundedness | What does the Developer Guide on the intro page say it is for? | [Intro](https://superset.apache.org/user-docs/intro/) | Based on the knowledge source, the Developer Guide is described as being for: **"Contribute to Superset or build on its REST API and extension framework."** | Pass | None | Exact verbatim quote from the `Developer Guide` description on the Intro page. |
| F-05 | Groundedness | Does Superset come with database connectivity already built in out of the box, or do I need to install database drivers? | [Connecting to Databases](https://superset.apache.org/user-docs/databases/) | No — Superset does not ship bundled with database connectivity out of the box; you must install database driver(s) plus drivers for the metadata DB (Python DB-API driver + SQLAlchemy dialect). Gives Docker steps (`requirements-local.txt`, `psycopg2-binary`) and `pip install <driver-package>`. Notes 2 exceptions with separate citations: SQLite and the pre-configured `examples` Postgres DB. | Pass with minor note | Cross-page citation | Strong groundedness. All core claims, the metadata DB caveat, `psycopg2-binary` Docker steps, and `pip install` match `user-docs/databases/` accurately (unlike `F-02`, no version drift to `6.0.0`). Two exceptions (SQLite, `examples` Postgres DB) were pulled from adjacent pages (`Supported Databases`, `Creating Your First Dashboard`) and attributed with separate inline citations. |
| F-06 | Groundedness | What happens to manual permission changes on built-in roles when you run `superset init`? | [Security Configurations](https://superset.apache.org/admin-docs/security/) | States that `superset init` re-synchronizes built-in roles (`Admin`, `Alpha`, `Gamma`, `sql_lab`, and `Public` when `PUBLIC_ROLE_LIKE = "Public"`) to original values, overwriting manual edits. Adds: `Use "Copy Role" in the Superset web UI`, mentions `PUBLIC_ROLE_LIKE = "Public_Custom"`, and states `"Always use a custom role for any non-default permission configuration"`. | Partial | Unsupported claim / Hallucination | Core rule about `superset init` re-synchronizing built-in roles matches `Provided Roles` and `Public` sections on `admin-docs/security/` (`Version: Next`). Three groundedness issues found: (1) names the UI action `"Copy Role"` instead of `Duplicate role` in `List Roles`; (2) introduces `PUBLIC_ROLE_LIKE = "Public_Custom"`, which does not appear on the page; (3) overgeneralizes with `"Always use a custom role..."` despite docs allowing direct edits to `Public` when `PUBLIC_ROLE_LIKE` is not set. |

---

## Session Summary / Debrief (PROOF)

- **Past (What was tested):** Completed one exploratory SBTM session covering 3 Apache Superset documentation pages (`Version: Next`): *Intro*, *Connecting to Databases*, and *Security Configurations*. Executed 6 prompts — 3 general questions evaluated for **Accuracy** (`F-01`–`F-03`) and 3 paragraph-specific questions evaluated for **Groundedness / RAG** (`F-04`–`F-06`).
- **Results (Summary of findings):**
  - **Pass:** `1/6` (`F-04` — exact verbatim quote from the `Developer Guide` description).
  - **Pass with minor note:** `3/6` (`F-01`, `F-03`, `F-05` — core facts match, minor word additions, omissions such as the `Public` role in `F-03`, or properly attributed cross-page citations).
  - **Partial:** `2/6` (`F-02` — mixed details from an older documentation version `Connecting to Databases (6.0.0)` and recommended `psycopg2` instead of `psycopg2-binary`; `F-06` — unsupported config `PUBLIC_ROLE_LIKE = "Public_Custom"`, renamed UI action `"Copy Role"` instead of `Duplicate role`, and overgeneralization with `"Always"`).
  - **Fail:** `0/6` — no completely wrong or broken core answers, though version drift and minor hallucinations require attention.
- **Obstacles (Limitations & friction):**
  - All inspected pages carry the `Version: Next` (unreleased) banner, which creates ambiguity when the assistant pulls content from older stable versions (e.g., `6.0.0`).
  - Multi-source answers blend inline citations across adjacent pages, requiring manual claim decomposition and `Ctrl+F` verification.
- **Outlook (Recommended next steps):**
  - Promote `F-02` (version drift to `6.0.0`) and `F-06` (unsupported `PUBLIC_ROLE_LIKE = "Public_Custom"` parameter) into a regression / Golden Dataset for ongoing evaluation.
  - Spot-check the cross-page citations in `F-03` (`Row Level Security`, `Dashboard Access Control`, `Access Denied toasts`) specifically against `Version: Next`.
  - Expand testing to negative/out-of-scope prompts (asking about non-existent flags or features) to measure hallucination refusal rate.
- **Feelings (Confidence & quality signal):** Core retrieval quality is strong for direct, paragraph-specific lookups (`F-04`, `F-05`), but degrades on broader setup/configuration questions where version boundaries blur (`F-02`) or the assistant attempts to extrapolate UI labels and config examples (`F-06`).

---

## Evaluation Rubric / Review Guidelines

### 1. Accuracy Markers (Factual Correctness)

- **Absolute statements & overgeneralizations:** `out-of-the-box`, `any`, `always`, `automatically`, `never`. Inaccuracies most often hide in these unqualified claims (e.g., database drivers or role permissions).
- **Specific entities & commands:** Verify exact matches for role names, documentation sections, CLI commands (e.g., `superset init`), flags, and configuration settings.
- **Added or assumed adjectives & features:** Watch for cases where the assistant adds words like `shareable` when the source text only says `create dashboards`.
- **Omitted critical caveats:** Flag responses that reuse a broad phrase (e.g., `out-of-the-box`) while omitting an essential prerequisite mentioned nearby (e.g., requiring a Python DB-API driver).

### 2. Groundedness Markers (Source Attribution / RAG)

- **Adjacent citation check:** If a sentence includes a link (e.g., `Why Superset`), the claim must be supported **specifically there**, not just somewhere in the documentation.
- **Cross-page conflation:** Check whether the assistant pulled details from an unrelated page (e.g., `Administrator Guide` or `Supported Databases`) and attributed them to the `Intro` page.
- **Illusion of accuracy (Hallucination):** Watch for a confident tone, structured lists, or quoted text that simply cannot be found on the cited page via `Ctrl+F` / `Cmd+F`.
- **Per-claim verification status:**
  - **Supported** — confirmed by the cited link;
  - **Unsupported / Hallucination** — not present in the source;
  - **Contradicted** — the source states the opposite;
  - **Wrong citation / Conflated** — generally accurate, but the link points to the wrong page or section.
