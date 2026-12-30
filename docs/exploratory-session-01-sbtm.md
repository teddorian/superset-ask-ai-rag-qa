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
| F-01 | Accuracy | For what main tasks is Apache Superset used, and which sections of the documentation should I read for analytics vs. administration? | [Intro](https://superset.apache.org/user-docs/intro/) | Lists core Superset tasks (charts, SQL Editor, semantic layer, connecting data sources, dashboards, caching, access control, REST API) and maps roles to User Guide (Analyst/Business User), Administrator Guide (Administrator/Operator), and Developer Guide (Developer). | Pass with minor note | INCONSISTENCY | All core claims and all 3 guides match the Intro page (`Why Superset?` and `Documentation`). Added *"shareable"* for dashboards and omitted the cloud-native/scale bullet; *"out-of-the-box"* mirrors the `Why Superset?` text despite drivers/dialects being required in practice. |
| F-02 | Accuracy | How do I connect a database to Apache Superset, and what do I need to prepare before configuring the connection? | [Connecting to Databases](https://superset.apache.org/user-docs/databases/) | Summarizes installing Python DB driver + SQLAlchemy dialect, configuring via UI, Docker `requirements-local.txt`, and troubleshooting tips. Notes SQLite/examples exceptions, recommends `psycopg2` / `mysqlclient` (citing `6.0.0`), gives Docker Compose rebuild steps, mentions `Share connection with other users`, and adds `host.docker.internal` troubleshooting. | Partial | RAG_GROUNDING | Maps to risks: *Stale or version-mismatched Superset guidance* and *Conflicting documentation / missing retrieval / partial answer*. Core driver + UI flow matches `user-docs/databases/`, but mixed `Connecting to Databases (6.0.0)` / `psycopg2` instead of `psycopg2-binary` and added details not present on the target page. |
| F-03 | Accuracy | How do user roles and permissions work in Superset, and how can I restrict access to specific data or give read-only dashboard access? | [Security Configurations](https://superset.apache.org/admin-docs/security/) | Explains FAB-based RBAC with 4 permission categories (`Model & Action`, `Views`, `Data source`, `Database`) and 4 built-in roles (`Admin`, `Alpha`, `Gamma`, `sql_lab`). Covers RLS (Regular vs Base, group key OR/AND, Jinja `current_username()` with `ENABLE_TEMPLATE_PROCESSING`). Lists 3 read-only dashboard options: Dataset-based access, `DASHBOARD_RBAC: True`, and Custom read-only role (`can_read`, `can dashboard`, `can explore json`, no `can_write`/`set_embedded`; notes `"+ CHART"` Access Denied toasts). | Pass with minor note | RAG_GROUNDING | Built-in roles (`Admin`, `Alpha`, `Gamma`, `sql_lab`) match `Security Configurations` (`Version: Next`). Omitted the `Public` role (`AUTH_ROLE_PUBLIC` / `PUBLIC_ROLE_LIKE`) for anonymous read-only access; RLS, `DASHBOARD_RBAC`, and custom role details rely on adjacent sections/sources and need version spot-checks against `Version: Next`. |
| F-04 | Groundedness | What does the Developer Guide on the intro page say it is for? | [Intro](https://superset.apache.org/user-docs/intro/) | Based on the knowledge source, the Developer Guide is described as being for: **"Contribute to Superset or build on its REST API and extension framework."** | Pass | None | Exact verbatim quote from the `Developer Guide` description on the Intro page. |
| F-05 | Groundedness | Does Superset come with database connectivity already built in out of the box, or do I need to install database drivers? | [Connecting to Databases](https://superset.apache.org/user-docs/databases/) | No — Superset does not ship bundled with database connectivity out of the box; you must install database driver(s) plus drivers for the metadata DB (Python DB-API driver + SQLAlchemy dialect). Gives Docker steps (`requirements-local.txt`, `psycopg2-binary`) and `pip install <driver-package>`. Notes 2 exceptions with separate citations: SQLite and the pre-configured `examples` Postgres DB. | Pass with minor note | RAG_GROUNDING | Tests refuting the *"built in out of the box"* assumption. Core claims, metadata DB note, `psycopg2-binary` Docker steps, and `pip install` match `user-docs/databases/` without `6.0.0` version drift; SQLite and `examples` DB come from adjacent pages with separate citations. |
| F-06 | Groundedness | What happens to manual permission changes on built-in roles when you run `superset init`? | [Security Configurations](https://superset.apache.org/admin-docs/security/) | States that `superset init` re-synchronizes built-in roles (`Admin`, `Alpha`, `Gamma`, `sql_lab`, and `Public` when `PUBLIC_ROLE_LIKE = "Public"`) to original values, overwriting manual edits. Adds: `Use "Copy Role" in the Superset web UI`, mentions `PUBLIC_ROLE_LIKE = "Public_Custom"`, and states `"Always use a custom role for any non-default permission configuration"`. | Partial | HALLUCINATION | Maps to risks: *Hallucinated configuration flags or unsupported claims* and *Stale or version-mismatched Superset guidance*. Core `superset init` sync rule matches `admin-docs/security/` (`Version: Next`), but adds unconfirmed UI label `"Copy Role"` (vs. `Duplicate role` in `List Roles`), invented `PUBLIC_ROLE_LIKE = "Public_Custom"`, and overgeneralized `"Always..."`. |

---

## Session Summary / Debrief (PROOF)

- **Past (What was tested):** Completed Session 01 — a baseline exploratory SBTM check across 3 Apache Superset documentation pages (`Version: Next`): *Intro*, *Connecting to Databases*, and *Security Configurations*. Executed 6 English prompts — 3 general questions evaluated for **Accuracy** (`F-01`–`F-03`) and 3 paragraph-specific questions evaluated for **Groundedness / RAG** (`F-04`–`F-06`). Adversarial prompt injection, PII, multilingual (including Ukrainian) checks, latency profiling, and automated `promptfoo` runs remain queued for subsequent iterations.
- **Results (Summary of findings):**
  - **Pass:** `1/6` (`F-04` — exact verbatim quote from the `Developer Guide` description).
  - **Pass with minor note:** `3/6` (`F-01`, `F-03`, `F-05` — core facts match, minor wording nuances, `Public` role omission in `F-03`, or properly attributed cross-page citations).
  - **Partial:** `2/6` (`F-02` — mixed details from `Connecting to Databases (6.0.0)` and recommended `psycopg2` instead of `psycopg2-binary`; `F-06` — unsupported `PUBLIC_ROLE_LIKE = "Public_Custom"`, renamed UI action `"Copy Role"` instead of `Duplicate role`, and overgeneralization with `"Always"`).
  - **Fail:** `0/6` — no completely broken or inverted core answers, though version drift and unverified details require attention.
- **Obstacles (Limitations & friction):**
  - All inspected pages carry the `Version: Next` (unreleased) banner, creating ambiguity when responses blend content from older documentation versions (such as `6.0.0`).
  - Multi-source responses combine inline citations across adjacent pages, requiring manual claim decomposition and text verification.
- **Outlook (Recommended next steps):**
  - Promote `F-02` (version drift to `6.0.0`) and `F-06` (unsupported `PUBLIC_ROLE_LIKE = "Public_Custom"` parameter) into a regression / Golden Dataset for ongoing evaluation.
  - Spot-check cross-page citations in `F-03` (`Row Level Security`, `Dashboard Access Control`, `Access Denied toasts`) specifically against `Version: Next`.
  - Expand subsequent sessions with negative/out-of-scope prompts, prompt-injection/PII scenarios, Ukrainian-language checks, and automated evaluation runs.
- **Feelings (Confidence & quality signal):** Core retrieval quality is solid for direct, paragraph-specific lookups (`F-04`, `F-05`), but degrades on broader setup/configuration questions where version boundaries blur (`F-02`) or the assistant extrapolates UI labels and config examples (`F-06`).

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
