# Engineering evidence · Доказательства компетенций

Review dates: 2026-12-01–2026-12-04. Independent projects are not commercial employment. Source review confirms implementation artifacts, not successful execution of tests or production scale.

| Competency | Public evidence | What to inspect |
| --- | --- | --- |
| Async Python / SQLAlchemy | [Zvuk database](https://github.com/DizzyZ7/Zvuk/blob/main/app/core/database.py) | Async engine, session factory, pool pre-ping |
| PostgreSQL concurrency / temporary state | [Zvuk state store](https://github.com/DizzyZ7/Zvuk/blob/main/app/core/state.py) | Atomic upserts, expiry checks, transaction advisory locks, connection-scoped locks and cleanup |
| Backend CI / automated quality gates | [ChainScribe CI](https://github.com/DizzyZ7/ChainScribe-API/blob/main/.github/workflows/ci.yml) | PostgreSQL and Redis services, lint, migration drift, Django checks, coverage gate and dependency audit |

## Private product case: Dota Exchange

Independent marketplace MVP. Public product: [dotaex.ru](https://dotaex.ru/). Source is private; no internal code or documentation is reproduced. Engineering focus: transaction integrity, concurrent purchase handling, deal lifecycle, external integrations and automated verification. Real-money payment processing and payouts are not presented as live. Review of private evidence requires permission.

## Commercial experience

HoReCa: support and automation across existing systems for five restaurant chains; CRM/helpdesk integrations, migration and troubleshooting. MedTech: web integrations, incident investigation and application security remediation. These cases are based on career history, not public customer source code. No unsupported percentages or customer volumes.

## Verified source and regression artifacts

| Competency | Artifact | Scope |
| --- | --- | --- |
| Python API race handling | [ChainScribe regression tests](https://github.com/DizzyZ7/ChainScribe-API/blob/main/blog/tests/test_missing_resource_handling.py), [PR #5](https://github.com/DizzyZ7/ChainScribe-API/pull/5) | Four named scenarios for a resource disappearing between lookup and mutation; expected HTTP 404 rather than 500. |
| Atomic resource creation and audit | [StormRelay integration test](https://github.com/DizzyZ7/StormRelay/blob/main/tests/integration/atomic_creation_test.go), [PR #57](https://github.com/DizzyZ7/StormRelay/pull/57) | Transaction boundary and audit consistency. |
| Tenant isolation | [StormRelay boundary tests](https://github.com/DizzyZ7/StormRelay/blob/main/tests/integration/tenant_boundary_test.go), [PR #55](https://github.com/DizzyZ7/StormRelay/pull/55) | Tenant-scoped source API and concurrent provisioning scenarios. |
| Go quality gates | [StormRelay CI](https://github.com/DizzyZ7/StormRelay/blob/main/.github/workflows/ci.yml), [SignalBox CI](https://github.com/DizzyZ7/SignalBox/blob/main/.github/workflows/ci.yml) | Race detector in StormRelay, formatting, vet, tests and builds; shell checks in SignalBox. |
| Durable queue design | [Zvuk queue](https://github.com/DizzyZ7/Zvuk/blob/main/app/services/queue.py), [PR #9](https://github.com/DizzyZ7/Zvuk/pull/9) | PostgreSQL notifications are wake-up hints, not durable messages; SQL jobs and orphaned leases. |
| Duplicate delivery, isolation and concurrency | [Zvuk DB integration tests](https://github.com/DizzyZ7/Zvuk/blob/main/tests/test_database_integration.py) | Duplicate callbacks, retry, queue limits, user isolation and independent delivery markers. |
| Security-oriented CLI regression testing | [Sentinel CLI tests](https://github.com/DizzyZ7/Sentinel/blob/main/tests/test_local_cli.py), [PR #27](https://github.com/DizzyZ7/Sentinel/pull/27) | Redaction, changed-file selection, baseline fingerprints, policy exit codes and unsafe-file handling. |
| Async processing | [Support Orchestrator Celery configuration](https://github.com/DizzyZ7/Intelligent-Support-Orchestrator-with-RAG-Async-Processing/blob/main/app/core/celery_app.py) | Redis broker and result backend; retrieval quality still unmeasured. |
| Network monitoring | [TelcoNet entrypoint](https://github.com/DizzyZ7/TelcoNet-Guardian/blob/main/app/main.py) | Async monitoring loop, SLA and Prometheus integration; no carrier-scale deployment claimed. |
| Computer vision | [Dodo CV implementation](https://github.com/DizzyZ7/dodo-cv-table-detector/blob/main/main.py) | ROI, background modeling and structured outputs; no measured model accuracy claimed. |
| Backend application composition | [WorkNest factory](https://github.com/DizzyZ7/worknest-api/blob/main/app/app_factory.py) | FastAPI factory and router; startup schema creation needs a migration-first review before production claims. |
| Developer tooling | [ForgeQuorum package configuration](https://github.com/DizzyZ7/Forge-Quorum/blob/main/pyproject.toml) | Python CLI entrypoint; autonomy and client compatibility not established by this artifact. |
| .NET foundation / delivery | [CargoPulse CI](https://github.com/DizzyZ7/CargoPulse/blob/main/.github/workflows/ci.yml), [PR #1](https://github.com/DizzyZ7/CargoPulse/pull/1) | Locked restore, formatting, build, vulnerability checks and container builds; foundation only, not a logistics platform in operation. |
| Self-hosted backend | [HomeLedger Compose](https://github.com/DizzyZ7/home-ledger/blob/main/docker-compose.yml) | PostgreSQL and service health checks; runtime verification pending. |

These are inspected source files and merged PR records. Test definitions and workflow configurations are not claims of a fresh passing test run. Historical PR status does not establish current coverage, reliability or production readiness.

## Engineering review paths

[Static bilingual review index](https://dizzyz7.github.io/dimashjanibekov.github.io/engineering.html) connects seven career directions to thirteen engineering cases, including commercial history and team projects. All case pages disclose their evidence limits.

| Topic | Review links | Evidence boundary |
| --- | --- | --- |
| Webhook delivery | [Claim and lease](https://github.com/DizzyZ7/SignalBox/blob/main/internal/storage/delivery_jobs.go), [atomic HTTP history](https://github.com/DizzyZ7/SignalBox/blob/main/internal/storage/delivery_history.go), [lease regression](https://github.com/DizzyZ7/SignalBox/blob/main/internal/storage/delivery_lease_test.go) | Stale worker fencing, retry and recorded results; at-least-once, not exactly-once. |
| Delivery analytics | [Analytics definitions](https://github.com/DizzyZ7/SignalBox/blob/main/docs/DELIVERY_ANALYTICS.md), [integration test](https://github.com/DizzyZ7/SignalBox/blob/main/internal/storage/delivery_analytics_test.go) | P50/P95 include queue and retry time; not measured production latency. |
| Security-oriented scanning | [Local scan](https://github.com/DizzyZ7/Sentinel/blob/main/app/services/local_scan.py), [SARIF](https://github.com/DizzyZ7/Sentinel/blob/main/app/services/local_sarif.py) | Git-aware discovery, redaction and baseline comparison; unconfirmed candidates. |
| Controlled developer workflows | [Runner](https://github.com/DizzyZ7/Forge-Quorum/blob/main/src/forgequorum/swarm.py), [scheduler](https://github.com/DizzyZ7/Forge-Quorum/blob/main/src/forgequorum/scheduler.py), [trust model](https://github.com/DizzyZ7/Forge-Quorum/blob/main/docs/ARCHITECTURE.md) | Explicit execution; worktrees are not a security sandbox; token reservations are not a monetary cap. |
| Offline speech | [Speech engines](https://github.com/DizzyZ7/voice_project_rhvoice/blob/main/app/core/speech.py), [orchestration](https://github.com/DizzyZ7/voice_project_rhvoice/blob/main/app/services/orchestrator_api.py) | Team competition project; offline engines and alert state, no measured industrial safety or latency claim. |
| AI evaluation | [Context extractor](https://github.com/DizzyZ7/GAZPROM_Intelligence_Cup_2026/blob/main/cases/ai-agent/mvp/ticket_context.py), [v2.3 benchmark](https://github.com/DizzyZ7/GAZPROM_Intelligence_Cup_2026/blob/main/cases/ai-agent/mvp/benchmarks/pulse-context-v2.3/README.md) | Synthetic holdout: all 120 reference pairs missed; pairwise F1=0; embedding provider not invoked on holdout. Experimental promotion rejected. Report reviewed, not reproduced. |
| Game backend | [PokePulse case](https://dizzyz7.github.io/dimashjanibekov.github.io/cases/pokepulse.html) | Private source review: wave transaction, persisted expiry, conditional capture and test definition. No private code or infrastructure details. |

### Browser-only architecture demonstrations

- [SignalBox: HTTP retry and lease recovery](https://dizzyz7.github.io/dimashjanibekov.github.io/cases/signalbox.html#interactive-demo).
- [Zvuk: duplicate callbacks and worker recovery](https://dizzyz7.github.io/dimashjanibekov.github.io/cases/zvuk.html#interactive-demo).
- [Dota Exchange: settlement and refund](https://dizzyz7.github.io/dimashjanibekov.github.io/cases/dota-exchange.html#interactive-demo) — simplified sample ledger without fees or real payments.

These deterministic scenarios are educational; they do not call production services or reproduce backend integration tests.

## Review queue

QA Microservices E2E, RAG retrieval quality, ChainScribe API and remaining repositories require deeper source and test-run verification. SignalBox delivery internals have been reviewed, but current integration tests and live delivery have not been independently executed. Private products remain private; no internal source links or documents are published. A configured test or coverage threshold is not a measured result.
