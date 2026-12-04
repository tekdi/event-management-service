# Service dependency map

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Every inbound and outbound connection of event-management-service, with evidence.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Inbound

| Caller | How | Routes | Evidence |
|---|---|---|---|
| Apps via shiksha-middleware | HTTP, token verified at the front door | 7 (see [api-inventory](../api/api-inventory.md)) | shiksha-middleware `apiConfig.ts:463-500` @ `1661352` **[Confirmed]** |
| pratham-middleware | Has event-service entries in its route config | not analysed here | `pratham-middleware/src/common/middleware/apiConfig.ts` (last commit 2024-09) **[Needs confirmation]** whether still in use |
| pratham-microservice cron jobs | Reads `/event/list` for notifications (08:00) and auto-attendance (00:00, 01:00) | list | This repo's `docs/multi-cohort-event-changes.md` §2 **[Needs confirmation]** (Q-EVT-01) |

## Outbound

| Target | Call | Purpose | Evidence |
|---|---|---|---|
| user-microservice | `POST {USER_SERVICE}/user/v1/list` | Map Zoom emails/usernames to user IDs | [`src/modules/attendance/attendance.service.ts:257`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L257) |
| user-microservice | `POST {USER_SERVICE}/user/v1/academicyears/list` | Active academic year | [`src/modules/attendance/attendance.service.ts:385`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L385) |
| user-microservice | `POST {USER_SERVICE}/user/v1/cohortmember/list` | Active learners of each cohort, 1,000 per page, up to 3 tries | [`src/modules/attendance/attendance.service.ts:421`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L421) |
| attendance-microservice | `POST {ATTENDANCE_SERVICE}/api/v1/attendance/bulkAttendance?userId=…` | Save present/absent, 250 records per call, `context=event` | [`src/modules/attendance/attendance.service.ts:309`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L309) |
| Zoom | `POST {ZOOM_AUTH_URL}?grant_type=account_credentials&account_id=…` | Access token | [`src/online-meeting-adapters/zoom/zoom.adapter.ts:64`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L64) |
| Zoom | `GET {ZOOM_PAST_MEETINGS}/{meetingId}/participants?page_size=100` | Participants, all pages | [`src/online-meeting-adapters/zoom/zoom.adapter.ts:99`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L99) |
| Kafka | Producer to `KAFKA_TOPIC` (default `event-topic`) | Event and attendee announcements | [`src/kafka/kafka.service.ts:170`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/kafka/kafka.service.ts#L170) |
| PostgreSQL | TypeORM | Own tables | `src/common/database-modules.ts` |

## Downstream consumers of the announcements

| Consumer | What it does | Evidence |
|---|---|---|
| shiksha-reports | On `event-topic`: `EVENT_CREATED`/`EVENT_UPDATED` → upsert; `EVENT_DELETED` → delete by `eventRepetitionId` | `shiksha-reports/src/kafka/kafka-consumer.ts:201,263`; `src/handlers/event.handler.ts:14,101` **[Confirmed]** |

Two mismatches with reports are described in [integration-overview](integration-overview.md) (TD-EVT-04).

```mermaid
flowchart LR
  subgraph inbound
    GW[shiksha-middleware]
    PMW[pratham-middleware?]
    PMS[pratham-microservice cron?]
  end
  GW --> EMS[event-management-service]
  PMW -.-> EMS
  PMS -.-> EMS
  EMS --> US[user-microservice]
  EMS --> AT[attendance-microservice]
  EMS --> Z[Zoom]
  EMS --> K[(Kafka)] --> REP[shiksha-reports]
  EMS --> PG[(PostgreSQL)]
```
