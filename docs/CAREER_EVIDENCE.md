# Engineering evidence · Доказательства компетенций

Review date: 2026-12-01. Independent projects are not commercial employment. Source review confirms implementation artifacts, not successful execution of tests or production scale.

| Competency | Public evidence | What to inspect |
| --- | --- | --- |
| Async Python / SQLAlchemy | [Zvuk database](https://github.com/DizzyZ7/Zvuk/blob/main/app/core/database.py) | Async engine, session factory, pool pre-ping |
| PostgreSQL concurrency / temporary state | [Zvuk state store](https://github.com/DizzyZ7/Zvuk/blob/main/app/core/state.py) | Atomic upserts, expiry checks, transaction advisory locks, connection-scoped locks and cleanup |
| Backend CI / automated quality gates | [ChainScribe CI](https://github.com/DizzyZ7/ChainScribe-API/blob/main/.github/workflows/ci.yml) | PostgreSQL and Redis services, lint, migration drift, Django checks, coverage gate and dependency audit |

## Private product case: Dota Exchange

Independent marketplace MVP. Public product: [dotaex.ru](https://dotaex.ru/). Source is private; no internal code or documentation is reproduced. Engineering focus: transaction integrity, concurrent purchase handling, deal lifecycle, external integrations and automated verification. Real-money payment processing and payouts are not presented as live. Review of private evidence requires permission.

## Commercial experience

HoReCa: support and automation across existing systems for five restaurant chains; CRM/helpdesk integrations, migration and troubleshooting. MedTech: web integrations, incident investigation and application security remediation. These cases are based on career history, not public customer source code. No unsupported percentages or customer volumes.

## Review queue

SignalBox, StormRelay, QA Microservices E2E, Intelligent Support Orchestrator and other repositories require additional source and test-run verification before their detailed implementation claims are added to this index. A configured test or coverage threshold is not a measured result.
