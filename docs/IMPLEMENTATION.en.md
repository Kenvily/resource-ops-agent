<img src="../frontend/public/app-icon.svg" width="40" height="40" alt="Resource Ops Agent icon" />

# Resource Ops Agent · Implementation

[简体中文](IMPLEMENTATION.md) · English

This guide describes the current implementation and its limits. See the [README](../README.en.md) and [operations guide](OPERATIONS.en.md).

## 1. Features and service boundaries

| Module | Responsibility |
| --- | --- |
| `clients`, `queries`, `core` | Mock/Live clients, fixed PromQL, response budgets, configuration, rate limits, and gateway |
| `history` | Latest snapshots, allocation history, rollups, coverage, synchronization, and migrations |
| `resources`, `workloads` | Server, GPU, and model statistics, actual usage history, and current ordinary containers |
| `agents`, `insights`, `efficiency` | Shared execution, verification, memory, evaluation, domain tools, and deterministic quota assessment |
| `investigations` | Idempotent tasks, ordered events, terminal states, evidence, and optional local feedback |
| `operations`, `analytics`, `validation` | Host observations, reports, issues, usage analytics, and read-only checks |
| `frontend/src` | Page coordination, typed clients, domain components, and shared hooks |

Prometheus data passes through fixed templates and identity checks before collection, backfill, and aggregation into PostgreSQL. React pages and authorized Agent tools share domain services that read committed data. Production reads use the database while a separate background loop collects data. Development compatibility paths may refresh snapshots or fill limited allocation gaps before reading. Without PostgreSQL, only basic Mock or Prometheus features are available. The UI cancels stale requests when scope changes and distinguishes stale, missing, failed, and canceled results. See [navigation](../frontend/src/navigation.ts).

## 2. Resource identity and metric semantics

Origin URLs are configured by environment, and collection calls the Prometheus HTTP API. Clients and models cannot supply arbitrary URLs, PromQL, or SQL.

- A GPU is identified by `(cluster,node,device_uuid)`. UUID aliases are normalized. Conflicting identities, ambiguous node mappings, and MIG partitions cannot stand in for complete devices.
- HAMi workload identity uses `namespace_name/pod_name/container_name`. Exact active database bindings outrank catalog rules. Conflicts remain unknown. Multiple workloads can share a GPU, so their GPU counts are not additive and whole-card usage is not attributed to individual workloads.
- Ordinary container usage must match the current Kubernetes State Metrics Pod UID, node, and runtime container ID. Its latest snapshot covers up to 500 rows on verified GPU nodes. Container history and general Agent tools for these containers are not implemented.

| Measurement | Interpretation |
| --- | --- |
| HAMi capacity and allocated memory | Virtual GPU memory quota. Capacity minus allocation is a quota calculation, with physical availability and scheduling assessed separately. |
| DCGM GPU utilization and framebuffer usage | Whole-card compute utilization and physical memory. Framebuffer metrics are originally in MiB. |
| DCGM temperature, XID, and ECC | Temperature drives review flags. XID is the latest code. Double-bit ECC is accumulated over the driver lifetime. |
| Host CPU, memory, and load | Five-minute idle-rate based CPU usage, `MemTotal - MemAvailable`, and runnable load. Aggregate CPU is weighted by logical cores. |
| Container CPU, memory, and declarations | cAdvisor five-minute CPU rate in cores and memory working set. Kubernetes requests and limits are separate declarations. |

Raw values and unit metadata are retained. MB and GB are decimal, while MiB is binary. Only verified units are converted. Successful absence can count as zero only under an explicitly verified contract. Query failures, NaN, missing samples, and partial results remain distinguishable. The zero-usage GPU count uses exact zero physical memory. A complete total requires a complete inventory.

## 3. Storage, synchronization, and quality

Schema 15 is built from [numbered migrations](../backend/app/history/migrations). Migrations verify mode, source, units, and zero semantics, then run under a maintenance lock in a transaction. A failed migration rolls back. Downgrades require matching code and a compatible backup.

| Data | Storage and retention |
| --- | --- |
| Current observations | Latest snapshots per cluster or entity, plus time-limited last known good data |
| Allocation history | Entity, sample and coverage tables, minute and five-minute data for roughly 2 and 8 days, and retained hourly history and rollups |
| GPU and host usage history | Minute, five-minute, and hourly data for roughly 2 days, 8 days, and four calendar months respectively |
| Host hourly points | Separate point and coverage tables with their own backfill checkpoints |
| Usage evidence and investigation records | Recent usage evidence for 2 days, investigation records for 90 days |
| Planning and operations records | Currently retained long term |
| Anonymous product events | 90 days, with UUID deduplication and hourly lazy cleanup on ingestion |

Rollups retain sum, min, max, valid count, expected count, and coverage. Means are weighted by valid observations. Allocation rates retain pointwise ratios. Never mix multiple granularities or scopes in one aggregate. A failed retry preserves the old trusted value without marking it fresh.

The UI displays up to 721 points per series and leaves at least 120 seconds for collection. The available windows are one hour, one day, one week, one month, three months, and all available history. Month windows follow Shanghai calendar months. Allocation history uses minute/five-minute/five-minute resolution for the first three windows and hourly thereafter. GPU usage and host trends use minute/five-minute/hourly respectively.

Snapshot and historical loops wait 30 and 60 seconds by default after a run. Host updates cover up to 30 recent minutes per round, with a 10-minute cooldown after failures or empty results. The workbench and asset pages read every 30 seconds, charts every minute. Raw resources usually expire after 120 seconds, and host, metric, and container snapshots after 180 seconds. Stale data does not contribute to complete current totals.

Host backfill can collect hourly points or aggregate minute inputs. Automatic selection uses hourly points only if no metric/cluster loses valid points and at least one gains them. An hourly point based on a recent five-minute rate cannot characterize an entire hour. The earliest discovered source timestamp does not prove coverage in between. Compare contributions only for adequately covered windows with matching granularity.

## 4. Agent, planning, and operations

The assistant resolves clear requests locally. Simple counts use snapshots without a model call. Complex change, coverage, and usage questions run in the shared [runtime](../backend/app/agents/runtime.py). The [registry](../backend/app/agents/registry.py) exposes bounded tools for snapshots, trends, coverage, checkpoints, and contributions. Change investigations compare the allocation numerator and capacity denominator, then reconcile node, Namespace, and Pod contributions.

The [verifier](../backend/app/agents/verification.py) retains references, fingerprints, time ranges, units, granularity, and coverage. Unverified units, mismatched scopes, or conflicting contributions prevent definitive attribution. A local history gap does not establish upstream data loss. The model receives only a minimized goal, anonymous references, and necessary statistics.

- Shared concurrency is two. Each round runs up to three tools, with separate model, tool, and timeout budgets. The runtime can request one correction for missing required evidence within budget.
- Model Markdown arrives through SSE. The server verifies factual placeholders, substitutes verified facts, and forwards checked paragraphs over NDJSON. Narration takes up to 25 seconds and counts against the overall budget. On error, interruption, or invalid citations, the UI can revert to verified facts.
- Task IDs support idempotent replay of frozen results. Follow-ups create new tasks, reuse or narrow context, and collect new evidence. [Task memory](../backend/app/agents/memory.py) limits each chain to four turns. Process restarts do not automatically resume tasks.

Usage review screens for a valid allocated GPU at the window end, at least 90% coverage, and average utilization at or below the configured threshold. Lifecycle signals and verified container metrics can help interpret a candidate. A low mean alone establishes neither sustained inefficiency nor recoverable quota. Planning checks per-device quota and historical minima, without claiming that a candidate will schedule. Reports are generated on demand. Local records and issue workflows preserve versions and do not modify workloads.

### Benchmarks and evaluation

The documented local service benchmark ran 280 read-only calls over seven query types with zero errors and no external requests. At concurrency four, resource summary p95 was 22.41 ms and three-month single-GPU history p95 was 27.72 ms. This short service-layer benchmark excluded HTTP and model calls. In a separate isolated Mock database test, 20 concurrent requests with one task ID triggered one synthetic worker execution, and 20 replays triggered none. The test also covered conflicting requests, cancellation, and late completion.

The [benchmark](../backend/app/agents/fixtures/benchmark_v1.json) has 24 synthetic cases, 16 development and 8 holdout. Rules and single-shot use the same fixed evidence. The multi-step agent chooses tools, without production deterministic supplementation. The [recorded trial](../backend/tests/fixtures/agent-smoke-20261106.json) includes early failures. On the final five unused holdouts, the raw single-shot output passed 4/5, while all three approaches passed 5/5 with a common verifier. Mean latency was about 1.30 seconds for single-shot and 7.43 for the agent, with 5,520 and 20,933 total tokens respectively. These results do not demonstrate gains from multi-step planning or generalization to production.

## 5. Analytics, APIs, and access

Analytics sends only enumerated events, event IDs, and random browser IDs. The server hashes the browser ID and uses receipt time. It does not store IP, user agent, raw URLs, questions, or workload labels. PV counts the initial view and normalized page changes. UV deduplicates across the selected window, while DAU deduplicates by Shanghai calendar day. These browser counts are distinct from person counts. Agent completion rate counts complete tasks among non-running tasks and does not measure answer correctness.

Current resources are under `/api/v1/overview` and related resource routes. History and resource-statistics APIs provide trends, while insights and efficiency APIs cover changes and quota or utilization checks. `/api/v1/agents/query` streams investigations. Operations and analytics have their own API groups. `/api/live` and `/api/ready` report process and current-snapshot readiness.

Typical SQL timeout is 5 seconds with a 1–4 connection pool. Prometheus defaults to 8 seconds, 4 MB, 10,000 series, and six active requests. Production checks the loopback hop, a shared transport secret, the HTTPS origin, and Host. Enterprise authentication, user-level authorization, recovery drills, and sustained-load validation remain deployment requirements. Source retention, trustworthy container signals, and representative evaluations are priorities for future work.
