# Repository inventory

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** What is in the event-management-service repository, branch by branch and folder by folder.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Repository

| Item | Value |
|---|---|
| Repository | `tekdi/event-management-service` |
| Default branch | `main` |
| Documented commit | `8cac78c` — 2026-11-30, "fix: enhance attendance marking logic to handle no participants and improve error handling" |
| History | 386 commits since 2024-03-06 (initial NestJS setup) |
| Language / framework | TypeScript, NestJS 10, TypeORM 0.3 on PostgreSQL, kafkajs **[Confirmed]** (`package.json`) |
| Repository's own docs | `README.md` is the unchanged NestJS starter text. `docs/multi-cohort-event-changes.md` and `docs/frontend-event-api-cohorts-guide.md` describe the 2026 multi-cohort change and are accurate against the code **[Confirmed]** |

## Branches

| Branch | Role | Evidence |
|---|---|---|
| `main` | Development line; documented here | default branch |
| `dev-release-1.0.0` | **Dev server deploys from this branch** on every push. Last commit 2025-06-23; **30 commits behind `main`** | `.github/workflows/main.yml` **[Confirmed]** |
| `release-1.0.0` | Older release line | branch list **[Inferred]** |
| `aspire-leaders`, `aspire-leaders-release-0.0.1` | Separate line, probably for the Aspire Leaders program; tags `al-v0.0.x` (latest `al-v0.0.21`, 2026-10-23) | names only **[Needs confirmation]** (Q-EVT-12) |
| `performance`, `rbac-changes`, `unit_test`, `copilot/*`, `revert-*` | Feature, experiment and revert branches | names only **[Inferred]** |

Release tags on `main`: `v0.1.x` → `v0.2.0` (2026-10-22). A tag starting with `v` builds an image and **also deploys to production automatically** — see [build-and-deployment](../devops/build-and-deployment.md).

## Folder map

| Path | Contents |
|---|---|
| `src/main.ts` | Starts the app: prefix `event-service`, Swagger at `/api/swagger-docs`, port 3000, CORS open |
| `src/app.module.ts` | Wires the modules; the permission middleware is commented out |
| `src/modules/event/` | Events: create, search, update. `event.service.ts` is ~1,860 lines and holds nearly all business logic |
| `src/modules/attendees/` | Who is attached to an event (mostly stubbed — see [event-attendees](../business-logic/event-attendees.md)) |
| `src/modules/attendance/` | Mark attendance from an online meeting (Zoom) and send it to the attendance service |
| `src/modules/permissionRbac/` | Role-permission table and CRUD endpoints; only used by the disabled middleware |
| `src/online-meeting-adapters/` | Meeting-provider adapter pattern; only `zoom/` exists |
| `src/kafka/` | Kafka producer (announcements to other services) |
| `src/common/` | Validation pipes, exception filter, logger, user-ID decorator, constants, response envelope |
| `src/middleware/permission.middleware.ts` | Role check against the `RolePermission` table — **not applied** |
| `src/config/routeConfig.js` | Route list for an older "interface" gateway; not imported anywhere **[Confirmed]** |
| `manifest/event-service.yaml` | Kubernetes Deployment + Service |
| `.github/workflows/` | 4 workflows: dev deploy, tag build, tag prod deploy, manual QA/prod deploy |
| `test/` | Default NestJS e2e skeleton |
| `src/.env.development` | Empty file (0 bytes) **[Confirmed]** |
