# Event creation and recurrence

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Rules applied when a session is created, and how a repeat rule becomes dated occurrences.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Entry: `POST /event-service/event/v1/create` → `EventController.create` ([`src/modules/event/event.controller.ts:58`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L58)) → `EventService.createEvent` ([`src/modules/event/event.service.ts:73`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L73)).

## Flow

```mermaid
flowchart TD
  A[Request body] --> B[ValidationPipe + DTO rules]
  B --> C[DateValidationPipe]
  C --> D[RegistrationDateValidationPipe]
  D --> E[RecurringEndDateValidationPipe]
  E --> F[AttendeesValidationPipe]
  F --> G{TIMEZONE set?}
  G -- no --> X1[400 Timezone not provided]
  G -- yes --> H{isRestricted = true?}
  H -- no --> X2[501 Public events not implemented!]
  H -- yes --> I{online + isMeetingNew = true?}
  I -- yes --> X3[501 Auto Generated Meetings not implemented]
  I -- no --> J[Save EventDetails]
  J --> K[Save Events]
  K --> L{isRecurring?}
  L -- no --> M[Save one EventRepetition]
  L -- yes --> N[Generate dates, check limit, bulk insert]
  N -- too many / none --> X4[Delete EventDetails + Events, 400]
  M --> P[Publish EVENT_CREATED]
  N --> P
  P --> Q[201 with event + first occurrence]
```

## Rules **[Confirmed]**

| # | Rule | Error | Where |
|---|---|---|---|
| 1 | Dates must be ISO strings **ending in `Z`** (UTC) | validation message | `EndsWithZConstraint`, [`src/common/pipes/event-validation.pipe.ts:372`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L372) |
| 2 | Start and end must be **later than now** (the message says "today or a future date", but the check is `<= now`) | `Start and End date must be today or a future date` | [`src/common/pipes/event-validation.pipe.ts:18`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L18) |
| 3 | End must be after start | `End date time should be greater than start date time` | same |
| 4 | A recurring event must start and end on the **same calendar day** | `Multiday events cannot be recurring` | [`src/common/pipes/event-validation.pipe.ts:29`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L29) |
| 5 | Only **private** events (`isRestricted: true`) | 501 `Public events not implemented!` | [`src/modules/event/event.service.ts:104`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L104) |
| 6 | Registration dates are only for public events, so effectively never allowed | `Cannot have registration date for restricted event` | [`src/common/pipes/event-validation.pipe.ts:93`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L93) |
| 7 | `status` must be `live` | validation message | `create-event.dto.ts` |
| 8 | Online: provider must be `Zoom` or `GoogleMeet`; `isMeetingNew` must be `false` and `meetingDetails.url` given (URL checked against the provider) | 501 if `isMeetingNew: true` | [`src/modules/event/event.service.ts:1475`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1475), `UrlWithProviderValidator` |
| 9 | Offline: `location` required; latitude/longitude optional | validation | DTO |
| 10 | `attendees` is accepted but **ignored** (always stored as `null`); for public events sending it is an error | `Attendees not required for public event` | [`src/modules/event/event.service.ts:1347`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1347), [`src/common/pipes/event-validation.pipe.ts:291`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L291) |
| 11 | Cohorts go in `metaData.cohortIds`; `multiSession` is recomputed by the server | — | entity hook |
| 12 | `TIMEZONE` must be configured | 400 `Timezone not provided` | [`src/modules/event/event.service.ts:1769`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1769) |
| 13 | Recurring: `EVENT_CREATION_LIMIT` must be > 0 and the number of dates must not exceed it | `Event creation limit unavailable` / `Event Creation Count exceeded` | [`src/modules/event/event.service.ts:1527`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1527) |

`createdBy` / `updatedBy` come from the token's `sub`, overwriting anything in the body.

## Repeat rule (`recurrencePattern`)

| Field | Meaning | Validation |
|---|---|---|
| `frequency` | `daily` or `weekly` | enum |
| `interval` | Every N days / weeks (default 1) | integer ≥ 1 |
| `daysOfWeek` | Weekly only: 0 = Sunday … 6 = Saturday | at least one |
| `recurringStartDate` | Must equal the event's start (same time) | `Event Start time does not match…` |
| `endCondition.type` | `endDate` or `occurrences` | required |
| `endCondition.value` | A `Z` date whose **time equals the event end time**, after the event start and in the future; or a whole number ≥ 1 | [`src/common/pipes/event-validation.pipe.ts:231`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L231), [`src/common/pipes/event-validation.pipe.ts:258`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L258), [`src/common/pipes/event-validation.pipe.ts:278`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L278) |

### How dates are generated (`generateEventOccurrences`, [`src/modules/event/event.service.ts:1615`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1615))

1. Convert the start to the configured `TIMEZONE` (for example 16:00 IST), so "every Monday" means Monday in that time zone.
2. **Daily:** add one date, then jump `interval` days; repeat.
3. **Weekly:** if the start day is one of `daysOfWeek`, it is the first date. Then move to the next listed weekday each time. After the **last** listed weekday of a week, skip `interval − 1` extra weeks ([`src/modules/event/event.service.ts:1752`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1752)) — so "every 2 weeks on Mon and Wed" works.
4. Stop when the count is reached (`occurrences`) or when the last date ends after `endCondition.value` (that last date is then removed).
5. Each date gets the event's start and end **times**, converted back to UTC.
6. Every date receives its own copy of the meeting details, with `occurrenceId: ''` and `attendanceMarked: false` for online events.

If the number of dates is 0 (`Event recurrence period insufficient`) or above the limit, the already-saved `Events` and `EventDetails` rows are deleted and the call fails ([`src/modules/event/event.service.ts:1539`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1539)). A non-recurring create has **no** such clean-up, and the three inserts are not in a transaction (TD-EVT-12).

**[Inferred]** Step 1 builds a `Date` from a formatted local string, so the result depends on the server's own time zone; it is correct when the container runs in UTC (the default for `node:alpine`). See TD-EVT-19.

## Response

`201` with the `Events` row plus the first occurrence (and, for recurring events, the number of occurrences) from `generateEventResponse` ([`src/modules/event/event.service.ts:1560`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1560)). An `EVENT_CREATED` message follows; publishing errors are ignored.
