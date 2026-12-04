# Error handling

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Response envelope, status codes and error messages returned by event-management-service.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Envelope **[Confirmed]** (`src/common/utils/response.ts`)

```json
{
  "id": "api.event.create",
  "ver": "1.0",
  "ts": "2026-01-01T00:00:00.000Z",
  "params": { "resmsgid": "<uuid>", "status": "successful | failed", "error": null, "errmsg": null },
  "responseCode": "<code>",
  "result": {}
}
```

The search response uses the literal `responseCode` value ``"OK`"`` with a stray back-tick ([`src/modules/event/event.service.ts:188`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L188)); the mark-attendance success envelope has its fields swapped (TD-EVT-09).

## Who formats errors

| Routes | Handler | Behaviour |
|---|---|---|
| Event create/list/update, mark attendance | `AllExceptionsFilter` (`src/common/filters/exception.filter.ts`) | `HttpException` → its status and message; **database error → 422 with the database's message**; anything else → 500 |
| Attendees | try/catch in the service | `500 Something went wrong` with `JSON.stringify(error)` in `params.error` |
| Role-permission, app | NestJS default | Nest's plain `{statusCode, message}` |

## Common errors

| Status | Message | Cause |
|---|---|---|
| 400 | `Timezone not provided` | `TIMEZONE` setting missing |
| 400 | `Event creation limit unavailable` | `EVENT_CREATION_LIMIT` missing or 0 (also blocks **updates**) |
| 400 | `Start and End date must be today or a future date` | Start or end not later than now |
| 400 | `Multiday events cannot be recurring` | Recurring event spanning two days |
| 400 | `Event Creation Count exceeded` | More dates than `EVENT_CREATION_LIMIT` |
| 400 | `Event recurrence period insufficient` | Repeat rule produced no dates |
| 400 | `Event End time does not match with Recurrence Start or End time` | `endCondition.value` time differs from the event end time |
| 400 | `Event not found` | Update of a past or unknown date |
| 400 | `Cannot Edit archived events` | Event is archived |
| 400 | `Event does not exist` | Mark attendance on a missing/offline/archived date or a different provider |
| 400 | `Meeting not found` / `No participants found for the meeting` | Zoom answer |
| 401 | `Invalid or missing token` | No `Bearer` header where the user ID is needed |
| 404 | `Event not found` | **Search with no results** |
| 404 | various | Attendee list by event, attendee update (stubbed) |
| 422 | database message | SQL error (for example a bad search value) |
| 500 | `Something went wrong in getting users` / `…while marking attendance` | user / attendance service failed |
| 501 | `Public events not implemented!`, `Auto Generated Meetings not implemented`, `Daily frequency is not implemented yet` | Not built |

Full list: `ERROR_MESSAGES` in `src/common/utils/constants.util.ts`.
