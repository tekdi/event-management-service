# Setup

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Steps to build and start event-management-service on a developer machine.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Status:** steps 1–3 verified in an isolated environment on 2026-12-04 (`npm ci` and `nest build` succeed). Steps 4–6 need a second developer to confirm against a real database **[Needs confirmation]**.

## Prerequisites

| Tool | Version | Evidence |
|---|---|---|
| Node.js | 20 or 22 (Docker image uses 22; prod workflow sets up 21.1.0 but builds in Docker) | `Dockerfile`, workflows |
| npm | bundled | `package-lock.json` |
| PostgreSQL | any recent; schema must already exist (no migrations) | — |
| Kafka | optional (`KAFKA_ENABLED=false`) | — |
| Zoom server-to-server app credentials | needed **at startup** even if you never mark attendance | `zoom.adapter.ts` `onModuleInit` |

## Steps

1. `git clone` your fork, `cd event-management-service`.
2. `npm ci`
3. `npm run build` (optional check).
4. Create a `.env` file in the **project root** (ConfigModule's default location) with the variables in [configuration](configuration.md). Use placeholder Zoom values if you will not test attendance; they only need to be non-empty.
5. Create the tables. There are no migrations: ask the team for a schema dump of a non-production database (Q-EVT-03).
6. `npm run start:dev`, then open `http://localhost:3000/event-service` (welcome text) and `http://localhost:3000/api/swagger-docs`.

## Gotchas

- `src/.env.development` is empty and not loaded by anything.
- Missing `USER_SERVICE`, `ATTENDANCE_SERVICE` or `ONLINE_MEETING_ADAPTER` crashes startup with a `TypeError` (`.trim()` on undefined) rather than the intended message.
- Missing `TIMEZONE` or `EVENT_CREATION_LIMIT` does **not** stop startup; requests fail later.
