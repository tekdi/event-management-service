# Event attendees

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** What the attendees module actually does today. Most of it is stubbed or disabled.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Since the multi-cohort change (2026), **who belongs to an event is decided by its cohorts**, not by an attendee list. The attendee list on create is ignored, and automatic attendee creation is commented out ([`src/modules/event/event.service.ts:83`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L83)). The attendees module is therefore mostly leftover code **[Confirmed]**.

## Endpoint by endpoint

| Endpoint | Real behaviour today | Evidence |
|---|---|---|
| `POST attendees/v1/create` | Inserts **one** row for the **caller** (`userId` = token `sub`) on `eventId`, `isAttended: null`, `duration: 0`. The "already registered" check is replaced by `const attendees = []`, so repeats create duplicates. Publishes `EVENT_CREATED` with the attendee row | [`src/modules/attendees/attendees.service.ts:27`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L27), [`src/modules/attendees/attendees.service.ts:54`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L54) |
| `POST attendees/v1/list` with `eventId` (alone or with `userId`) | Database lookup commented out → **always 404** | [`src/modules/attendees/attendees.service.ts:119`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L119), [`src/modules/attendees/attendees.service.ts:170`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L170) |
| `POST attendees/v1/list` with `userId` only | Runs `SELECT * FROM "Users" WHERE "userId"='…'` — a table this service does not own — then lists that user's attendee rows. Works only if a `Users` table exists in this database **[Needs confirmation]** | [`src/modules/attendees/attendees.service.ts:136`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L136) |
| `PATCH attendees/v1` | Lookup commented out (`attendees = null`) → **always 404**. Also not allowed at the front door | [`src/modules/attendees/attendees.service.ts:295`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L295) |
| `DELETE attendees/v1` with `eventId` | Deletes all attendee rows of the event; publishes `EVENT_DELETED` with `{eventId}` (shiksha-reports reads that as an event deletion and fails validation) | [`src/modules/attendees/attendees.service.ts:204`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L204) |
| `DELETE attendees/v1` with `userId` | Deletes that user's rows on **every** event; no message | [`src/modules/attendees/attendees.service.ts:224`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L224) |
| `DELETE attendees/v1` with both | **501** Not Implemented | [`src/modules/attendees/attendees.service.ts:235`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L235) |

Errors inside these handlers are answered as `500 Something went wrong` with the serialised error in the body.

## Open point

Whether any app still calls these endpoints, and whether the module should be removed, is Q-EVT-08.
