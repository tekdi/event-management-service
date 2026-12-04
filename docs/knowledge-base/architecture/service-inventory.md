# Service inventory

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** The single runtime service in this repository and what it depends on.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Service | Runtime | Port | Global prefix | Kubernetes name | Image |
|---|---|---|---|---|---|
| event-management-service | Node.js (Docker `node:22.23.4-alpine`), NestJS 10 | 3000 ([`src/main.ts:22`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L22)) | `/event-service` ([`src/main.ts:8`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L8)) | Deployment and Service `eventmanagement` (`manifest/event-service.yaml`) | AWS ECR, tag = Git tag |

## Modules inside the service

| Module | Responsibility | Endpoints |
|---|---|---|
| Event | Create, search and update events and their dated occurrences | 3 |
| Attendees | Attach users to an event | 4 (1 stubbed, 1 partly) |
| Attendance | Pull participants from Zoom, compare with cohort rosters, send present/absent to the attendance service | 1 |
| Role permission | CRUD on the `RolePermission` table | 4 (internal only) |
| App | Welcome message at `GET /event-service` | 1 |
| Kafka | Announces event and attendee changes | — |
| Online-meeting adapter | Zoom API access (login, past-meeting participants) | — |

## What it depends on

| Dependency | Kind | Required? |
|---|---|---|
| PostgreSQL | Own database (tables `EventDetails`, `Events`, `EventRepetition`, `EventAttendees`, `RolePermission`) | Yes |
| user-microservice | HTTP: users by email/username, active academic year, cohort members | Only for attendance marking |
| attendance-microservice | HTTP: `POST /api/v1/attendance/bulkAttendance` | Only for attendance marking |
| Zoom API | HTTP: OAuth (account credentials) + past-meeting participants | Zoom settings are checked at **startup** ([`src/online-meeting-adapters/zoom/zoom.adapter.ts:37`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L37)) |
| Kafka | Producer to `KAFKA_TOPIC` (default `event-topic`) | Optional (`KAFKA_ENABLED`) |
