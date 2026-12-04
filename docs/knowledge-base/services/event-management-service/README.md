# event-management-service

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Service landing page: what it is, how to run it, and where to read more.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## What it is

The platform's **timetable**: online and in-person sessions for cohorts, each expanded into dated occurrences, plus Zoom-based attendance that is handed to the attendance service. Full picture: [system-overview](../../architecture/system-overview.md).

## Quick facts

| Item | Value |
|---|---|
| Base path | `/event-service` on port 3000 |
| Endpoints | 13 (7 exposed through shiksha-middleware) |
| Tables | `EventDetails`, `Events`, `EventRepetition`, `EventAttendees`, `RolePermission` |
| Calls | user service, attendance service (V1 bulk), Zoom |
| Publishes | Kafka `event-topic` (default) |
| Login check | None of its own; decodes the token for the user ID |
| Tests | 14 tests, 3 of 5 suites fail; not run in CI |
| Deploy | Dev from `dev-release-1.0.0`; `v*` tag → production automatically; manual QA/prod workflow |

## Read next

- Run it locally: [setup](setup.md), [configuration](configuration.md), [local-development](../../developer-guide/local-development.md)
- Business rules: [creation](../../business-logic/event-creation-and-recurrence.md), [search](../../business-logic/event-search.md), [updates](../../business-logic/event-updates.md), [attendance](../../business-logic/online-meeting-attendance.md)
- Problems: [troubleshooting](troubleshooting.md), [technical-debt-register](../../technical-debt/technical-debt-register.md)
