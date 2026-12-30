# Apache Superset Ask AI & RAG Evaluation

Independent QA evaluation project assessing response accuracy, documentation groundedness, and failure modes of **Apache Superset Ask AI** alongside a decoupled local evaluation setup (`Ollama` + `llama3.2:3b` / `promptfoo`).

## Key Highlights from Exploratory Session 01

- **Scope:** 3 Apache Superset documentation pages (`Version: Next` / docs): *Intro*, *Connecting to Databases*, and *Security Configurations* (6 prompts across accuracy and RAG groundedness).
- **Results (`6` checks):** `1` Pass, `3` Pass with minor note, `2` Partial, `0` Fail.
- **Notable Findings:**
  - **Version drift & cross-page blending (`F-02`):** Mixed details from older docs (`6.0.0`, `psycopg2`) and adjacent pages with `Version: Next` (`psycopg2-binary`).
  - **Unsupported config & UI naming (`F-06`):** Introduced `PUBLIC_ROLE_LIKE = "Public_Custom"` not present in the source docs and referred to `"Copy Role"` instead of `Duplicate role`.
  - **Strong direct lookup on narrow claims (`F-04`, `F-05`):** Exact quote match for the *Developer Guide* description and accurate core driver/Docker guidance with explicit source citations.

## Repository Structure

- [Master Test Plan](docs/master-test-plan.md) — dual-environment architecture, risk matrix, RAG evaluation strategy, acceptance criteria, and failure taxonomy.
- [Exploratory Test — Session 01](docs/exploratory-session-01-sbtm.md) — SBTM charters, test cases (`F-01`–`F-06`), PROOF debrief, and accuracy/groundedness rubric.

---

## Status

**Work in progress — Baseline completed (`Session 01`).**

The `Master Test Plan` defines the full target scope (accuracy, groundedness, security, multilingual, and automated regression). This repository currently reflects **Iteration 1**: baseline exploratory verification of 3 English documentation pages. Subsequent sessions will expand coverage to negative/out-of-scope prompts, prompt injection, Ukrainian queries, and local `promptfoo` automation.
