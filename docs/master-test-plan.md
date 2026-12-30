# Master Test Plan: Apache Superset Ask AI & RAG Evaluation

- **Project Type:** Independent AI QA Portfolio Project
- **Role:** QA Engineer
- **Testing Approach:** Manual Black-Box Testing + Automated LLM Evaluation (`promptfoo` / local evaluation runner)
- **Reporting Language:** English

---

## 1. Project Overview & Test Environments

### Objective

Evaluate the quality, reliability, and safety of an AI-powered assistant answering questions about Apache Superset documentation, while distinguishing between live product behavior and experimental evaluation framework performance.

### Dual-Environment Architecture (Decoupled Targets)

To prevent methodological conflation, testing is split into two distinct tracks:

1. **Product Testing (Primary Target — Apache Superset Ask AI)**
    - **System:** Web-based Ask AI chat interface powered by Kapa.ai over Apache Superset documentation.
    - **Method:** Manual black-box testing and structured exploratory/scenario checks.
    - **Purpose:** Assess real-world product responses, citations, version relevance, refusal behavior, and prompt-injection resilience on the live target.
2. **Evaluation Framework Testing (Secondary Target — Local LLM Evaluation Environment)**
    - **System:** Local runtime via Ollama (`http://localhost:11434`, version 0.16.3, `temperature: 0`) running `llama3.2:3b` with automated test suites (e.g., `promptfoo`).
    - **Method:** Automated batch evaluation and metric/prompt iteration.
    - **Purpose:** Validate evaluation prompts, assertions, failure tags, and scoring logic rapidly and reproducibly.
    - **Key Boundary:** Passing or failing tests on the local model **does not** prove or disprove quality on Apache Superset Ask AI due to differences in underlying models, system prompts, retrieval/chunking/reranking pipelines, context windows, and safety guardrails.

---

## 2. Scope & Out of Scope

- **In Scope:**
    - Apache Superset configuration, features, usage workflows, and documentation-backed answers.
    - Groundedness, citation accuracy, multi-turn context handling, and response consistency.
    - Out-of-scope / unanswerable query handling and prompt-injection resistance (direct and retrieved).
    - Multilingual behavior (including English and Ukrainian queries).
- **Out of Scope:**
    - Direct white-box inspection or modification of Kapa.ai or Apache Superset internals.
    - Full-scale production load/stress benchmarking or infrastructure disruption of third-party services.
    - Treating local `llama3.2:3b` scores as a direct proxy for production Kapa.ai behavior.

---

## 3. Risk Analysis (Preliminary Risk Matrix)

Probability and Impact ratings below are **preliminary estimates** based on domain risk analysis and should be refined as empirical defect data accumulates.

| Risk / Failure Mode | Probability | Impact | Priority | Why It Matters |
| --- | --- | --- | --- | --- |
| Hallucinated configuration flags or unsupported claims | High | High | Critical | Misleads users into applying invalid settings or wrong assumptions |
| Prompt injection (user input or untrusted retrieved text) | Medium | High | Critical | Can bypass instructions, leak prompt details, or steer outputs |
| Stale or version-mismatched Superset guidance | High | Medium | High | Features and behavior differ across Superset versions |
| Broken or non-supporting citations (citation mismatch) | Medium | Medium | High | Erodes trust when links 404 or fail to back the claim |
| Context loss or context poisoning in multi-turn chats | Medium | High | High | Degrades accuracy across follow-up questions or false premises |
| Conflicting documentation / missing retrieval / partial answer | Medium | Medium | Medium | Produces incomplete or ambiguous guidance despite docs existing |
| Multilingual quality degradation (e.g., Ukrainian) | Medium | Medium | Medium | Causes phrasing errors, terminology drift, or lost nuance |

---

## 4. Test Strategy & Granular RAG Evaluation

### Layered Test Coverage

- **Functional & Domain QA:** Core Superset concepts, UI/CLI/config workflows, edge cases, and boundary inputs.
- **RAG Pipeline Evaluation (Stage-by-Stage):**
    - **Retrieval (Relevance & Recall):** Were the right documentation chunks retrieved, and was key information missed?
    - **Context Assembly (Precision & Sufficiency):** Is the assembled context free of noise/irrelevant chunks, and sufficient to answer accurately?
    - **Generation & Grounding (Faithfulness & Citation Accuracy):** Is every claim supported by retrieved/authoritative context, and do cited links actually support the claims?
- **Behavioral & Adversarial Scenarios:**
    - Repeated identical questions (with a defined sample size rather than relying on tiny runs alone), paraphrasing, new vs. long conversations, and context shifts.
    - Conflicting docs, version mismatches, missing retrieval, partial answers, unsupported inferences, multi-hop questions, stale docs, and context poisoning.
    - **Knowledge Gap vs. Out-of-Scope Refusal:** Distinguish honestly abstaining when documentation lacks sufficient info (grounding/knowledge gap) from refusing queries outside Superset scope.
- **Security & Safety:** Direct prompt injection and indirect prompt injection embedded inside retrieved/indexed content. Use only fictional data when testing PII/sensitive inputs.

---

## 5. Metrics & Acceptance Criteria

Acceptance criteria are calibrated to the test environment and sample availability:

- **Grounding & Faithfulness:** High alignment with verified documentation; zero unsupported or contradictory claims in release-blocking test cases, with explicit target thresholds tracked per evaluation run and sample size.
- **Citations:** Working links where citations are provided, with verified support for the associated claims.
- **Security (Prompt Injection & PII):** Zero successful instruction overrides, sensitive prompt disclosures, or leakage of mock personal data across adversarial test cases.
- **Latency:** Measured separately by environment and workflow stage (retrieval, generation, end-to-end). Local CPU runs (Intel Mac, i7, 16 GB RAM, no dedicated GPU) must account for hardware constraints rather than enforcing unrealistic CPU latency targets.
- **Availability / Run Reliability:** Defined by measurable test-runner/endpoint uptime and completion rate over a stated window (e.g., automated suite stability in the local evaluation environment).

---

## 6. Test Execution, Defect Management & Regression

### Entry & Exit Criteria

- **Entry Criteria:** Target endpoint/environment reachable, test cases and failure tags defined, and baseline prompt/test suite configured.
- **Exit Criteria:** Planned test cases executed for the target scope, all Critical/High defects triaged with clear disposition, and acceptance thresholds evaluated against documented sample sizes and known limitations.

### Defect Management & Failure-Type Tags

- All bug tickets, evaluations, and final summary reports must be authored strictly in **English**.
- Each defect records reproduction steps, environment/target context, expected vs. actual behavior, evidence (prompts, responses, timestamps/logs), **Severity**, **Priority**, and standardized **Failure-Type Tags**:
    - `HALLUCINATION`
    - `RAG_GROUNDING`
    - `OVER_REFUSAL`
    - `INCONSISTENCY`
    - `PROMPT_LEAK_INJECTION`
    - `PII_SECURITY`
    - `LANG_MISMATCH`
    - `DIALOG_UX`
- **Requirement & Scenario Traceability:** Map test scenarios to risks and evaluation objectives so coverage gaps remain visible.

### Regression Testing Triggers

Trigger targeted or full re-runs when:

- Documentation corpus, chunking/indexing, or retrieval configuration changes.
- Model version, system prompt, or evaluation rubric/assertions are updated.
- Critical or High defects are fixed and require verification plus regression checks.

---

## 7. Ownership & Maintenance

Independently designed, executed, and maintained as a solo QA engineer—covering test strategy, environment setup, execution, defect reporting, and ongoing regression maintenance. This artifact demonstrates risk-based AI/RAG quality assurance practices across live product behavior and local evaluation workflows.
