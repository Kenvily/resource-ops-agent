<div align="center">
  <img src="frontend/public/app-icon.svg" width="88" height="88" alt="Resource Ops Agent icon" />
  <h1>Resource Ops Agent</h1>
  <p><a href="README.md">简体中文</a> · English</p>
  <p><strong>Resource monitoring · Evidence-based investigation · Decision support</strong></p>
  <p>A resource operations platform and read-only investigation agent for Kubernetes GPU clusters.</p>
  <p><a href="#quick-start">Quick start</a> · <a href="docs/IMPLEMENTATION.en.md">Implementation</a> · <a href="docs/OPERATIONS.en.md">Operations</a></p>
</div>

## What it solves

Resource data is scattered across clusters and monitoring dashboards. A single allocation or utilization chart rarely explains what changed, whether the observations are reliable, or what to check next. Resource Ops Agent combines Prometheus collection, PostgreSQL history, and bounded investigations. Originally called GPU Resource Center, it now also tracks host CPU, system memory, and ordinary container resources on GPU nodes.

| View | Capabilities |
| --- | --- |
| Workbench | Resource inventory, GPUs with zero observed memory usage, actual usage, and cluster status |
| Assets | Server and GPU details, utilization, temperature, and historical drill-downs |
| Business models | Explicit workload attribution, category and version searches, related Pods and GPUs |
| Analysis | Multi-resource trends, a natural-language assistant, change diagnosis, and usage investigations |
| Planning | Screen candidates by GPU memory quota and compare historical risk |
| Operations | Generate reports manually, review metric flags, and link issues to investigations |
| Data and runtime | Review sync coverage, runtime health, and anonymous usage statistics |

Example questions: Why is three months of CPU history incomplete? Did allocation grow, or did total capacity shrink? What else might explain high GPU allocation and low utilization?

## Project demo

The PDFs use authorized, redacted historical snapshots. The watermark shows the observation date.

[Project overview PDF](assets/project-overview.pdf) · [Workbench](assets/screenshots/01-workbench.pdf) · [Servers](assets/screenshots/02-servers.pdf) · [GPU assets](assets/screenshots/03-gpus.pdf) · [History](assets/screenshots/04-history.pdf) · [Assistant](assets/screenshots/05-assistant.pdf) · [Planning](assets/screenshots/06-planning.pdf) · [Usage](assets/screenshots/07-usage.pdf)

## Agent design

Simple lookups and quota assessments use domain services directly. Complex investigations use a shared runtime with allowlisted tools, validated parameters, bounded concurrency and rounds, timeouts, cancellation, idempotency, and fallback.

```mermaid
flowchart LR
    U[Question or follow-up] --> G[Resolve goal and scope]
    G --> R[Shared Agent Runtime]
    R --> T[Read-only tools]
    T --> D[(PostgreSQL)]
    T --> E[Verify evidence and hypotheses]
    E -->|More evidence needed and budget remains| R
    E --> A[Stream Markdown answer]
    R <--> M[Task memory and execution records]
    P[Prometheus] --> C[Collect, backfill, aggregate]
    C --> D
```

Tools combine snapshots, history, coverage, checkpoints, and workload contributions. Server-side verification checks figures, units, references, and attribution. Follow-ups inherit or narrow scope and fetch fresh evidence. A chain allows up to four turns. The model writes Markdown, while the server fills factual placeholders and streams checked paragraphs. The evaluation compares rules, single-shot inference, and multi-step investigation.

[Runtime](backend/app/agents/runtime.py) · [Tools](backend/app/agents/registry.py) · [Verification](backend/app/agents/verification.py) · [Memory](backend/app/agents/memory.py) · [Evaluation](backend/app/agents/evaluation.py)

## Technology

React 19, TypeScript, Vite, FastAPI, Pydantic, httpx, PostgreSQL, Psycopg, Prometheus HTTP API, and DeepSeek API. The single-instance application separates collection from reads and stores minute, five-minute, and hourly history. Tests use Pytest and Playwright, with Ruff, mypy, and synthetic evaluation for additional checks.

## Quick start

Install Python 3.11+, Node.js 22+, and npm. The basic Mock demo needs no GPU, internal network, or model key.

```bash
python -m venv .venv
.venv/bin/pip install -r backend/requirements.lock
.venv/bin/pip install -e './backend[dev]'
if [ ! -f .env ]; then cp .env.example .env; fi
npm ci --prefix frontend
npm run build --prefix frontend
./scripts/start-backend.sh
```

Open **http://127.0.0.1:17979**. A fresh installation defaults to Mock and preserves an existing `.env`. For confirmed Mock data, set both memory units to `MB` and `ALLOCATION_ABSENCE_IS_ZERO=true`. Verify source semantics before configuring Live.

Full history, the assistant, investigation records, and usage analytics require PostgreSQL 14+. Model calls require an API key and authorization to process data. See the [operations guide](docs/OPERATIONS.en.md).

## Validation and limits

Core tests run offline with Mock data. Database tests use disposable databases. Browser tests cover normal flows, missing data, failures, internal HTTP, and mobile layouts. The small synthetic evaluation has yet to show that multi-step agents outperform a strong rule baseline.

HAMi allocation measures virtual GPU memory quota. Zero observed physical memory usage does not guarantee schedulability, and low utilization alone does not establish waste. The service exposes no Shell, SSH, kubectl, or infrastructure mutation tools. External deployment requires authentication, TLS, and access-control validation.

[Implementation guide](docs/IMPLEMENTATION.en.md) · [Operations guide](docs/OPERATIONS.en.md) · [Development constraints (Chinese)](AGENTS.md)
