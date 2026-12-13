# Justin - AI Engineer | Prompt Engineer | ML Engineer | AI Manager

Focus: **AI & Process Automation**, **Data Pipelines**, and **Local-First Systems** in Python and TypeScript.
The three public showcases below combine deterministic-first routing, strict schema contracts, local Ollama inference, and verifiable governance.

---

## Featured Showcases

### 1. ProcessGate-AI - Hybrid B2B Invoice Processing Gate

> **Repository:** [**realAquus/ProcessGate-AI-showcase**](https://github.com/realAquus/ProcessGate-AI-showcase)

<p align="center">
  <a href="https://github.com/realAquus/ProcessGate-AI-showcase">
    <img src="assets/processgate-ai-preview.png" alt="ProcessGate-AI Management and ROI Dashboard" width="100%" />
  </a>
</p>

Sending every incoming B2B invoice directly to a cloud LLM creates avoidable token costs, exposes raw PII (IBANs, emails, VAT IDs) and prompt injections, and leaves decisions without a verifiable audit trail. **ProcessGate-AI** runs deterministic parsing, business rules, a TTL Redis PII vault, and a prompt-injection filter before routing only unresolved cases to local Ollama models with optional cloud escalation, backed by a SHA-256 hash-chained PostgreSQL audit log, drift checks, and a Human-in-the-Loop review queue. In the 1,000-case benchmark (seed=42, deterministic mock mode), it reaches **85.0% straight-through processing**, resolves **76.0% of cases with 0 LLM tokens**, blocks **100% (45/45) of prompt injections** with **0% false auto-approvals**, and cuts total processing cost by **95.0%** compared to the manual baseline.

![Python 3.12](https://img.shields.io/badge/Python_3.12-1e293b?style=flat-square&logo=python&logoColor=38bdf8)
![FastAPI](https://img.shields.io/badge/FastAPI-1e293b?style=flat-square&logo=fastapi&logoColor=10b981)
![Pydantic v2](https://img.shields.io/badge/Pydantic_v2-1e293b?style=flat-square&logo=pydantic&logoColor=e92063)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL_16-1e293b?style=flat-square&logo=postgresql&logoColor=60a5fa)
![Redis 7](https://img.shields.io/badge/Redis_7-1e293b?style=flat-square&logo=redis&logoColor=f87171)
![Polars](https://img.shields.io/badge/Polars-1e293b?style=flat-square&logo=polars&logoColor=e2e8f0)
![Ollama](https://img.shields.io/badge/Ollama-1e293b?style=flat-square&logo=ollama&logoColor=f8fafc)
![React 19](https://img.shields.io/badge/React_19_%2B_TS-1e293b?style=flat-square&logo=react&logoColor=38bdf8)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-1e293b?style=flat-square&logo=docker&logoColor=38bdf8)

---

### 2. FlowForge Local - Code-First Workflow & API Automation Engine

> **Repository:** [**realAquus/FlowForge-showcase**](https://github.com/realAquus/FlowForge-showcase)

<p align="center">
  <a href="https://github.com/realAquus/FlowForge-showcase">
    <img src="assets/flowforge-preview.png" alt="FlowForge Local Run Inspector and Step Waterfall Trace UI" width="100%" />
  </a>
</p>

Browser-based drag-and-drop workflow tools become hard to maintain when pipelines need Git code reviews, strict schema checks, idempotent retries, and fixed AI budgets. **FlowForge Local** is a self-hosted, code-first workflow engine defined in Git-versioned YAML specs with strict Pydantic v2 contracts at every step boundary, HMAC-SHA256 webhooks, Redis Streams workers, read-only DuckDB/SQL connectors, a SHA-256 LLM response cache, and a Dead-Letter Queue supporting 1-click payload repair and replay (including direct handoff to ProcessGate-AI). In the 500-event load and fault benchmark, it achieves **100% atomic webhook deduplication (10/10)**, **100% automatic recovery from transient HTTP 503/429 faults (75/75)** without repeating prior steps, a **28.5% Redis LLM cache hit rate**, and **0 silent data corruptions** across 50 malformed payloads.

![Python 3.12](https://img.shields.io/badge/Python_3.12-1e293b?style=flat-square&logo=python&logoColor=38bdf8)
![FastAPI](https://img.shields.io/badge/FastAPI-1e293b?style=flat-square&logo=fastapi&logoColor=10b981)
![Pydantic v2](https://img.shields.io/badge/Pydantic_v2-1e293b?style=flat-square&logo=pydantic&logoColor=e92063)
![PostgreSQL 16](https://img.shields.io/badge/PostgreSQL_16-1e293b?style=flat-square&logo=postgresql&logoColor=60a5fa)
![Redis Streams](https://img.shields.io/badge/Redis_Streams-1e293b?style=flat-square&logo=redis&logoColor=f87171)
![DuckDB](https://img.shields.io/badge/DuckDB-1e293b?style=flat-square&logo=duckdb&logoColor=facc15)
![Ollama](https://img.shields.io/badge/Ollama-1e293b?style=flat-square&logo=ollama&logoColor=f8fafc)
![React + TS](https://img.shields.io/badge/React_%2B_TS-1e293b?style=flat-square&logo=react&logoColor=38bdf8)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-1e293b?style=flat-square&logo=docker&logoColor=38bdf8)

---

### 3. MailSweeper - Local-First Email Triage & Safe Cleanup Engine

> **Repository:** [**realAquus/MailSweeper-showcase**](https://github.com/realAquus/MailSweeper-showcase)

<p align="center">
  <a href="https://github.com/realAquus/MailSweeper-showcase">
    <img src="assets/mailsweeper-preview.png" alt="MailSweeper Cluster Review UI" width="100%" />
  </a>
</p>

Cleaning large mailboxes with simple bulk filters or cloud AI classifiers risks exposing private mail or permanently deleting legal and financial records. **MailSweeper** runs ordered protection rules locally before sending only ambiguous commercial mail to an offline/local Ollama model, then moves approved sender clusters to a staging folder through SHA-256-confirmed dry-run plans, mandatory PDF receipt exports, and a SQLite journal with full rollback (never permanently deleting messages). In the 2,000-message synthetic benchmark (seed=42), stage-1 rules resolve **89.0% of messages with 0 model calls**, achieving **1.0 cleanup precision** with **0 protected messages** entering a cleanup cluster or reaching the LLM.

![Python 3.12](https://img.shields.io/badge/Python_3.12-1e293b?style=flat-square&logo=python&logoColor=38bdf8)
![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=60a5fa)
![IMAP RFC 6851](https://img.shields.io/badge/IMAP_RFC_6851-1e293b?style=flat-square)
![Ollama](https://img.shields.io/badge/Ollama-1e293b?style=flat-square&logo=ollama&logoColor=f8fafc)
![React + TS](https://img.shields.io/badge/React_%2B_TS-1e293b?style=flat-square&logo=react&logoColor=38bdf8)
![Playwright](https://img.shields.io/badge/Playwright_E2E-1e293b?style=flat-square&logo=playwright&logoColor=10b981)
![Mypy Strict](https://img.shields.io/badge/Mypy_Strict-1e293b?style=flat-square&logo=python&logoColor=94a3b8)

---

## Engineering Focus by Role

Implementation details, schemas, and full benchmark reports live in the three showcase repositories linked above.

### AI Engineer

- **Evaluation & Benchmarks:** Automated unit, integration, property, security, and Playwright E2E suites in CI, paired with synthetic benchmarks (1,000 invoices, 500 workflow events, 2,000 emails) tracking accuracy, safety gates, and P50/P95 latencies.
- **Retries & Fault Recovery:** Schema-invalid LLM outputs retry with validation feedback; transient HTTP 429/5xx faults recover via per-step exponential backoff without repeating completed steps; uncertain cases escalate to human review.
- **Dead-Letter Queue & Rollback:** Failed workflow runs (schema errors, budget limits, exhausted retries) land in a lossless DLQ with 1-click full replay, resume from failed step, or live payload repair; mailbox cleanups default to dry-run staging plans with SQLite journals and full rollback.
- **Drift Monitoring:** Sliding-window monitoring compares unknown-category rates, schema-failure rates, review rates, and average AI confidence against configured baselines.

### Prompt Engineer

- **Strict Schema Contracts:** All model outputs are validated against strict Pydantic v2 schemas (no undeclared fields) or JSON-schema-constrained Ollama chat outputs at temperature 0, routing parse failures or low-confidence responses to review.
- **Deterministic Post-AI Checks:** Extracted invoice data must pass arithmetic line-item sum checks, minimum confidence thresholds (0.85), and empty risk-flag gates before auto-approval.
- **Prompt-Injection Defense:** Bilingual (EN/DE) pre-inference screening blocks 45/45 benchmark injections before any model call; inputs are truncated, PII-masked, and passed as untrusted JSON behind strict category gates.
- **Prompt Versioning & Cache Keys:** Prompts are explicitly versioned and SHA-256-hashed per AI decision for auditability; Git-versioned YAML prompts feed canonical SHA-256 Redis cache keys so prompt or schema changes never serve stale responses.

### ML Engineer

- **Model Scope:** None of the three repositories train or fine-tune custom ML models; inference relies on pre-trained local Ollama or OpenAI-compatible models wrapped in deterministic rule and contract layers.
- **Data & Evaluation Pipelines:** Focus on typed ingestion, Polars analytics, read-only DuckDB/PostgreSQL reporting, deterministic benchmark evaluators, and sliding-window drift checks.
- **Benchmark Transparency:** Published benchmark metrics run with deterministic mock providers (seed=42) for zero-GPU, API-key-free reproducibility. They verify routing, safety gates, retries, and caching end-to-end, not live LLM accuracy on unseen production data.

### AI Manager

- **Deterministic-First Economics:** AI is skipped whenever rules decide safely at zero token cost - resolving 76.0% of benchmark invoices (95.0% cost reduction, 95.0 hours saved across 1,000 cases) and 89.0% of benchmark emails without LLM calls, backed by hard EUR per-run budget caps and Redis response caching (28.5% hit rate at 0.00 EUR).
- **Privacy & Secret Hygiene:** IBANs, emails, phone numbers, VAT IDs, and contact names are masked into a TTL-bounded local Redis vault before storage or inference (1,500 entities masked, 0 raw PII stored); runtime secrets are resolved only at call time and redacted from traces and UI logs.
- **Audit & Governance:** Append-only SHA-256 hash-chained audit logs (2,921 verified benchmark entries), Human-in-the-Loop review queues with structured corrections, and JSON/Markdown EU AI Act compliance report exports.
- **Self-Hosted Rollout:** Docker Compose stacks and loopback-only local UIs boot into an empty production state separate from benchmark data, switching cleanly between mock verification, local Ollama, and hybrid cloud APIs via configuration.

---

## Core Engineering Stack

| Area | Technologies & Practices |
| :--- | :--- |
| **Backend & Data Pipelines** | `Python 3.12`, `FastAPI`, `Pydantic v2`, `SQLAlchemy 2.0`, `Alembic`, `PostgreSQL 16`, `Redis 7`, `SQLite`, `DuckDB`, `Polars` |
| **Local-First & Hybrid AI** | `Ollama`, `OpenAI-compatible APIs`, deterministic rule gates, PII vaults, prompt guards, SHA-256 response caching, EUR budget caps |
| **Frontend, Ops & Quality** | `React`, `TypeScript`, `Vite`, `Tailwind CSS`, `Docker Compose`, `GitHub Actions`, `Ruff`, `Mypy (strict)`, `Pytest`, `Playwright` |
