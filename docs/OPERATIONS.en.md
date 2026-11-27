<img src="../frontend/public/app-icon.svg" width="40" height="40" alt="Resource Ops Agent icon" />

# Resource Ops Agent · Operations and deployment

[简体中文](OPERATIONS.md) · English

Run commands from the repository root unless indicated otherwise. See the [README](../README.en.md) for installation and the [implementation guide](IMPLEMENTATION.en.md) for architecture. [Example environment](../.env.example) and [Settings](../backend/app/core/config.py) define the complete configuration. Preserve your existing `.env` and restart after editing it.

## 1. Start, stop, and develop

```bash
./scripts/start-backend.sh
./scripts/start-backend.sh --reload
./scripts/start-backend.sh --port 8002
./scripts/dev.sh
```

Choose one startup mode per port. The unified launcher starts a managed local PostgreSQL instance, checks and migrates the database, then starts the backend. Start external or Docker databases separately. Ctrl+C stops the application and leaves PostgreSQL running. Hot reload does not reload `.env`. The backend defaults to port 17979 and serves `frontend/dist`. After frontend changes, run `npm run build --prefix frontend` and refresh the browser. The development script runs Vite on port 5173. Use `ss -ltnp 'sport = :17979'` to inspect the backend listener. Binding to `0.0.0.0` requires accessing the actual server address and including that host in `ALLOWED_HOSTS`.

## 2. Configuration

| Setting | Default and purpose |
| --- | --- |
| `DATA_MODE` | `mock`. Live requires both approved Prometheus origins. |
| `HISTORY_DATABASE_URL` | Empty. Use separate Mock and Live databases. |
| `MEMORY_CAPACITY_UNIT`, `MEMORY_ALLOCATION_UNIT` | `unverified`. Configure after verifying source units. |
| `ALLOCATION_ABSENCE_IS_ZERO` | False. Enable only for confirmed successful absence of allocation. |
| `HISTORY_SYNC_ENABLED` | False. Background quota history synchronization. |
| `OPERATIONS_METRICS_ENABLED` | False. Current GPU and Kubernetes metrics, devices, and actual usage history. |
| `HOST_METRICS_ENABLED`, `WORKLOAD_METRICS_ENABLED` | False. GPU node history and current ordinary container metrics. |
| `EFFICIENCY_ENABLED`, `EFFICIENCY_VERIFIED_DEVICE_MODELS` | False and empty. Independent usage collection and exact models verified for container signals. |
| `RESOURCE_MODEL_CATALOG_FILE` | Empty. Path to an optional business model JSON catalog. |
| `OPERATIONS_GPU_TEMPERATURE_C` | 85. Confirm against hardware specifications. |
| `OPERATIONS_WORKSPACE_ENABLED`, `INVESTIGATION_FEEDBACK_ENABLED` | False. Optional local writes. Keep disabled in production. |
| `ANALYTICS_ENABLED` | True. Anonymous events and investigation statistics require PostgreSQL. |

Example Live configuration. Verify units and absence semantics before use.

```dotenv
DATA_MODE=live
PROM_YZ_URL=<approved Prometheus origin for cluster A>
PROM_ZW_URL=<approved Prometheus origin for cluster B>
HISTORY_DATABASE_URL=<separate Live database connection string>
HISTORY_SYNC_ENABLED=true
```

Backfill takes time. Disabling a feature preserves stored data. Usage analytics starts at enablement. Database failure does not fall back to direct page queries against Prometheus.

| Setting | Default |
| --- | --- |
| `SNAPSHOT_SYNC_INTERVAL_SECONDS` | 30 seconds after each round |
| `SNAPSHOT_REFRESH_MIN_INTERVAL_SECONDS` | 5-second cross-process cooldown |
| `HISTORY_SYNC_INTERVAL_SECONDS` | 60 seconds after each round |
| `HISTORY_CHUNK_POINTS` | 30 points per batch |
| `HISTORY_QUERY_FILL_CHUNKS`, `HISTORY_FILL_COOLDOWN_SECONDS` | 2 development blocks, 30-second cooldown. Set fill blocks to 0 in production. |
| `RESOURCE_BACKFILL_HOURS_PER_TICK` | 6 per cluster, configurable from 1 to 12 |
| `API_REQUESTS_PER_MINUTE`, `API_REQUEST_BURST` | 60 and 30. The process-wide budget is four times these values. |

### Model and workload attribution

```dotenv
LLM_ENABLED=true
LLM_DATA_PROCESSING_AUTHORIZED=true
DEEPSEEK_API_KEY=<local API key>
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-flash
```

Enable model calls only with data-processing authorization. Keep keys out of Git and chat. Key, quota, network, timeout, and budget errors cause fallback. Check `/api/v1/insights/capabilities` for configuration status. Reverse proxies must allow streaming, disable buffering, and propagate cancellations.

See the [catalog example](../config/business-models.json) and [schema](../backend/app/resources/catalog.py). Use an empty or redacted catalog for Mock demos. Keep `model_key` stable. Selectors constrain cluster and identity fields. Exact matches take priority, then longest prefixes. Conflicts remain unknown. Exact container mappings take precedence. An explicit empty `RESOURCE_MODEL_MAPPINGS` closes current bindings while preserving old versions.

## 3. Database maintenance

The native script requires PostgreSQL to be installed already. Run `init` for a new instance. The local instance uses port 5432 and stores its files in `.local/postgres/`. Stop the app before the database, and leave PostgreSQL data and WAL files under PostgreSQL management.

```bash
.venv/bin/python scripts/postgres-local.py init
.venv/bin/python scripts/postgres-local.py status
.venv/bin/python scripts/postgres-local.py backup
.venv/bin/python scripts/postgres-local.py start
.venv/bin/python scripts/postgres-local.py psql
.venv/bin/python scripts/postgres-local.py stop
```

Docker is optional. Set a strong `HISTORY_POSTGRES_PASSWORD` and a matching URL-encoded connection string. The example database and user are `gpu_history`. Avoid sharing port 5432 with the native instance.

```bash
docker compose --env-file .env -f deploy/compose.postgres.yml up -d
```

For schema 15 upgrades, stop the old backend and back up before running the launcher. Migrations are transactional and reject incompatible data contracts. Standalone maintenance uses these commands:

```bash
PYTHONPATH=backend .venv/bin/python -m app.history.cli init
PYTHONPATH=backend .venv/bin/python -m app.history.cli status
PYTHONPATH=backend .venv/bin/python -m app.history.cli sync
PYTHONPATH=backend .venv/bin/python -m app.history.cli backfill --batches 2
```

`discover` finds upstream history bounds without proving coverage. `rollup --batches 4` aggregates local samples. `repair` resets progress while retaining observations. `validate` checks stored constraints. Failed batches can be rerun. Restore backups into a new isolated database, then verify the contract and key records.

### Long host history

```bash
.venv/bin/python scripts/backfill-host-history.py --window 3mo --strategy sample --batch-hours 24
.venv/bin/python scripts/backfill-host-history.py --window 3mo --status
```

Sampling uses an hourly grid by default. Use `--cluster yz/zw` or `--batches` to bound the work. Timeouts shrink batches, and already committed work survives interruption. For hourly means, extrema, and valid-minute counts, use `--strategy aggregate --batch-hours 6` with minute-level source data. Logs and PIDs are under `.local/logs/` and `.local/run/`.

## 4. Troubleshooting and production

Check ports, credentials, schema, and data contracts on startup failure. Check source freshness, identity, units, and feature flags for missing metrics. For history gaps, inspect checkpoints, coverage, and backfill errors. For model fallback, check authorization, credentials, quota, network access, and evidence. HTTP 429 indicates a rate limit, 409 a conflict, and 503 unavailable storage or collection. `/api/live` checks process liveness. `/api/ready` checks the current snapshot. OpenAPI is available at `/docs`.

Keep production configuration separate.

```dotenv
PRODUCTION_MODE=true
PRODUCTION_PUBLIC_ORIGIN=https://roc.internal.example:8443
ALLOWED_HOSTS=["roc.internal.example"]
GATEWAY_SHARED_SECRET=<independent 32–128 character URL-safe random value>
HISTORY_QUERY_FILL_CHUNKS=0
OPERATIONS_WORKSPACE_ENABLED=false
INVESTIGATION_FEEDBACK_ENABLED=false
```

Configure the [Nginx template](../deploy/nginx.conf.example) to overwrite any client-supplied shared-secret header using a private include. Verify certificates, authentication, access groups, revocation, and bypass protection before running a single worker.

```bash
PYTHONPATH=backend .venv/bin/python -m app.history.cli init
.venv/bin/python -m uvicorn app.main:app --app-dir backend \
  --host 127.0.0.1 --port 17979 --no-access-log --no-proxy-headers
```

Production acceptance also requires enterprise authentication and authorization, TLS and network isolation, backup and recovery checks, and business validation. Keep database ports, private labels, Live screenshots, and credentials private.

## 5. Tests, evaluation, and export

```bash
.venv/bin/python -m pytest backend/tests -q
.venv/bin/ruff check backend/app backend/tests
.venv/bin/mypy --config-file backend/pyproject.toml backend/app
npm run typecheck --prefix frontend
npm run build --prefix frontend
```

Database tests can clear tables. Point them only at an isolated, disposable Mock database.

```bash
TEST_HISTORY_DATABASE_URL='postgresql://user:password@127.0.0.1:5432/gpu_history_test' \
  .venv/bin/python -m pytest backend/tests -q
```

Start an isolated Mock instance before running Playwright. The following overrides collection and model settings from the local environment.

```bash
DATA_MODE=mock PROM_YZ_URL= PROM_ZW_URL= RESOURCE_MODEL_CATALOG_FILE= \
  MEMORY_CAPACITY_UNIT=MB MEMORY_ALLOCATION_UNIT=MB ALLOCATION_ABSENCE_IS_ZERO=true \
  HISTORY_DATABASE_URL= HISTORY_SYNC_ENABLED=false HOST_METRICS_ENABLED=false \
  WORKLOAD_METRICS_ENABLED=false OPERATIONS_METRICS_ENABLED=false EFFICIENCY_ENABLED=false \
  LLM_ENABLED=false OPERATIONS_WORKSPACE_ENABLED=false INVESTIGATION_FEEDBACK_ENABLED=false \
  PRODUCTION_MODE=false SNAPSHOT_REFRESH_MIN_INTERVAL_SECONDS=0 \
  API_REQUESTS_PER_MINUTE=600 API_REQUEST_BURST=100 \
  .venv/bin/python -m uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8001 --no-access-log
```

```bash
cd frontend
npx playwright install chromium --only-shell
PLAYWRIGHT_BASE_URL=http://127.0.0.1:8001 npm run test:e2e
```

Database-backed browser suites use `EFFICIENCY_TEST_BASE_URL` or `ARCHIVE_TEST_BASE_URL` and skip without their fixtures. Test screenshots use Mock data and go into `frontend/test-results/`.

```bash
.venv/bin/python scripts/evaluate-agent.py --provider scripted
PYTHONPATH=backend .venv/bin/python scripts/validate-production.py --runs 8 --concurrency 4
```

Scripted evaluation checks protocols. DeepSeek evaluation requires authorization and credentials and incurs usage costs. Inspect `task_success` rather than using exit status as a quality measure. Results default to `.local/validation/`. Production validation uses read-only database access, optionally bounded local HTTP reads, and no model calls. `--strict` returns 2 because enterprise acceptance still requires manual review.

For authorized showcase exports, install Playwright Chromium, build the frontend, and run:

```bash
node scripts/export-showcase.mjs --authorized-real-data
```
 Add `--deck-only` to update only the project overview. Use `--value-evidence <JSON path>` with the `service` and `task_consistency` benchmark reports to include measured values. Run `scripts/benchmark_agent_tasks.py` only against an isolated Mock database with a name ending in `_test`. Exports use a read-only Live connection and do not call Prometheus or the model. Review the generated PDFs for any identifying free text before release.

## 6. Git and local files

Develop on `develop` and merge into `main` with `git merge --no-ff develop`. Keep private configurations, local data, backups, deployment bundles, and Live screenshots out of Git. Rebuildable test and tool caches are safe to clear. Application environments, installed packages, deployed frontend assets, and database directories may be in active use.
