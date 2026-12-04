# API-to-database mapping

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Which tables each endpoint reads (R), writes (W) or deletes (D).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Endpoint | EventDetails | Events | EventRepetition | EventAttendees | Other |
|---|---|---|---|---|---|
| `POST event/v1/create` | W (D on failed recurring create) | W (D on failure) | W (bulk for recurring) | — | Kafka |
| `POST event/v1/list` | R | R | R | — | — |
| `PATCH event/v1/:id` | R, W (may insert a copy) | R, W (may insert a new series) | R, W, **D** (schedule changes) | — | Kafka |
| `POST attendance/v1/markeventattendance` | R (provider, metadata) | — | R | — | Zoom, user service, attendance service |
| `POST attendees/v1/create` | — | — | — | W | Kafka |
| `POST attendees/v1/list` | — | — | — | R (by user only) | R `"Users"` |
| `PATCH attendees/v1` | — | — | — | (stubbed) | — |
| `DELETE attendees/v1` | — | — | — | D | Kafka (event case only) |
| `role-permission/*` | — | — | — | — | R/W/D `RolePermission` |
| `GET /` | — | — | — | — | — |

Attendance records are **not** stored here; they go to the attendance service with `contextId = eventRepetitionId`.
