# Integration overview

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Contracts with Zoom, the user service, the attendance service and Kafka consumers, including known mismatches.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Zoom

- Login: Server-to-Server OAuth "account credentials" grant. Basic auth from `ZOOM_USERNAME:ZOOM_PASSWORD` (in Zoom terms these are the app's client ID and secret **[Inferred]**), account `ZOOM_ACCOUNT_ID` ([`src/online-meeting-adapters/zoom/zoom.adapter.ts:62`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L62)).
- Data: past-meeting participants, paged 100 at a time through `next_page_token`. Only rows with `status === 'in_meeting'` are used ([`src/online-meeting-adapters/zoom/zoom.adapter.ts:135`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L135)).
- Matching key: `user_email` (when `markAttendanceBy = email`) or the Zoom display `name` (when `username`), compared case-insensitively with the user service's `email` / `username`.
- At startup the adapter checks that all five `ZOOM_*` settings exist and prints them with `console.log` (password masked, account username shown) ([`src/online-meeting-adapters/zoom/zoom.adapter.ts:37`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L37)).

## User service

Three calls during attendance marking, each with the caller's `Authorization` header and `tenantid` header. The cohort-member call asks only for `status: active`, `role: Learner` in the active academic year ([`src/modules/attendance/attendance.service.ts:432`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L432)). A 404 is treated as "empty cohort"; 5xx is retried up to 3 times with 1 s / 2 s back-off.

## Attendance service (V1 bulk)

| Field sent | Value |
|---|---|
| `attendanceDate` | From request (`yyyy-mm-dd`) |
| `contextId` | The event **repetition** ID |
| `context` | `event` |
| `scope` | From request |
| `userAttendance[]` | `{ userId, attendance: present/absent, metaData: { duration, autoMarked: true, joinTime, leaveTime } }` |

Sent in chunks of 250 because larger bodies were rejected (413) ([`src/modules/attendance/attendance.service.ts:306`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L306)). Responses of both shapes (`responses` or `successresults` + `errors`) are merged.

## Kafka announcements

| Trigger | `eventType` in message | Key | `data` |
|---|---|---|---|
| Event created | `EVENT_CREATED` | eventId | `{ eventData, eventDetailsData, eventRepetitionData[] }` |
| Event updated (any edit) | `EVENT_UPDATED` | eventId | same, re-read from the database |
| Partly created event cleaned up | `EVENT_DELETED` | eventId | `{ eventId, deletedAt }` |
| Attendee created | **`EVENT_CREATED`** | attendee ID | the attendee row |
| Attendees deleted for an event | **`EVENT_DELETED`** | eventId | `{ eventId }` |
| Attendee updated (unreachable, stubbed) | `EVENT_UPDATED` | attendee ID | the row |
| Attendees deleted for a user | _nothing published_ | — | — |

Evidence: [`src/kafka/kafka.service.ts:170`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/kafka/kafka.service.ts#L170), [`src/modules/event/event.service.ts:1800`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1800), [`src/modules/attendees/attendees.service.ts:428`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L428).

### Mismatches with shiksha-reports **[Confirmed across repositories]**

1. **Attendee messages look like event messages.** Same topic, same `EVENT_*` names. Reports sends them to the event upsert/delete handler, whose validation fails because the payload has no `eventDetailsData` / `eventRepetitionId`.
2. **`EVENT_DELETED` carries `eventId`, reports expects `eventRepetitionId`.** Deletions never reach reports. In practice the event service only emits it when cleaning up a failed create.
3. Occurrence rows deleted during a schedule change are not announced individually; reports only receives the new `EVENT_UPDATED` snapshot **[Inferred]**.

Also: Kafka client ID defaults to `tracking-service` (copied from another repo) ([`src/kafka/kafka.service.ts:17`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/kafka/kafka.service.ts#L17)), and failed publishes are swallowed in `publishEvent` ([`src/modules/event/event.service.ts:1844`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1844)).

## Front door (shiksha-middleware)

| Allowed at the front door | Handler exists? |
|---|---|
| `POST event/v1/create`, `POST event/v1/list`, `PATCH event/v1/:id` | yes |
| `POST attendance/v1/markeventattendance` | yes |
| `POST attendees/v1/create`, `POST attendees/v1/list` | yes |
| `POST attendees/v1` | **no** (404) |
| `DELETE attendees/v1` | yes |
| _not allowed:_ `PATCH attendees/v1`, all `role-permission/*`, `GET /` | — |
