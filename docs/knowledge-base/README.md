# event-management-service knowledge base

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Entry point to the evidence-backed technical documentation of `tekdi/event-management-service`.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Produced from source code for the Pratham codebase discovery assignment. It follows the folder structure and file names of the assignment brief and of the user-microservice (tekdi/user-microservice#899), attendance-microservice (tekdi/attendance-microservice#43) and tracking-microservice knowledge bases.

## How to read this documentation

| Label | Meaning |
|---|---|
| **[Confirmed]** | Visible in code at the documented commit, with file and line |
| **[Inferred]** | Concluded from code; evidence stated |
| **[Needs confirmation]** | Not establishable from the repository; listed in [open-questions.md](open-questions.md) |

Line references point to commit `8cac78c` and drift as code changes. No secrets, credentials or personal data are included. IDs are prefixed `TD-EVT-` and `Q-EVT-`.

## Repository covered

| Repository | Branch | Commit | Status |
|---|---|---|---|
| `tekdi/event-management-service` | `main` | `8cac78c` (2026-11-30) | First pass complete — pending team review |

## Start here

1. [architecture/system-overview.md](architecture/system-overview.md) — what the service is, in plain language
2. [business-logic/event-creation-and-recurrence.md](business-logic/event-creation-and-recurrence.md) and [online-meeting-attendance.md](business-logic/online-meeting-attendance.md) — the main rules
3. [technical-debt/technical-debt-register.md](technical-debt/technical-debt-register.md) — 26 findings
4. [open-questions.md](open-questions.md) — 15 questions

## Contents

| Folder | Documents |
|---|---|
| `architecture/` | repository-inventory, service-inventory, service-dependency-map, system-overview, application-architecture, authentication-authorization, integration-overview |
| `database/` | database-overview, data-dictionary, er-diagram, indexes-and-constraints, migrations, service-table-mapping |
| `api/` | api-inventory (13 endpoints, with front-door exposure), reference/event-management-service/ (5 files), authentication-guide, error-handling |
| `postman/` | event-management-service.postman_collection.json (13 requests, variables only) |
| `services/event-management-service/` | README, setup, configuration, troubleshooting |
| `developer-guide/` | local-development |
| `business-logic/` | event-creation-and-recurrence, event-search, event-updates, event-attendees, online-meeting-attendance, feature-to-code-mapping, api-to-database-mapping |
| `devops/` | build-and-deployment, docker-and-local-infrastructure, logging-and-monitoring |
| `production-support/` | troubleshooting-guide, incident-runbook |
| `technical-debt/` | technical-debt-register, dependency-inventory, test-coverage-and-gaps, initial-code-review |
| root | [glossary.md](glossary.md), [open-questions.md](open-questions.md) |

## Coverage note

**Covered:** all 13 endpoints (reference generated from controller and DTO syntax trees), all 5 entities, every configuration setting, the four CI/CD workflows and the Kubernetes manifest, Git history (branches, tags, the unmerged index script), and every service flow traced method by method. Front-door exposure was checked against shiksha-middleware `main` @ `1661352`; Kafka consumption was checked against shiksha-reports.

**Verified by running (isolated environment, 2026-12-04):** `npm ci`, `nest build` (succeed), `npx jest` (12 of 14 tests pass, 3 of 5 suites fail), `npm audit --package-lock-only --omit=dev`.

**Not covered or partial:**
- Running the service against a database, so response payloads are documented from code, not captured responses.
- The live database schema (Q-EVT-03).
- `pratham-microservice` (not provided), which per this repository's docs reads events for notifications and auto-attendance.
- Branches other than `main` (`aspire-leaders`, `performance`, `rbac-changes`, …), except where noted.
- Setup steps 4–6 need a second developer to confirm.

**Method:** TypeScript compiler API for endpoints, DTOs and entities; manual tracing; cross-repository checks. No application code was modified; no migrations, deployments or calls to shared environments were made.
