# Event search

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How `POST /event/v1/list` finds sessions, which filters exist, and the known risks in how the query is built.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Entry: `EventController.findAll` → `EventService.getEvents` ([`src/modules/event/event.service.ts:127`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L127)) → `createSearchQuery` ([`src/modules/event/event.service.ts:192`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L192)).

## What it returns

One row **per dated occurrence**, joined with its series and its event details (`er.*, e.*, ed.*`), plus `isEnded` (end time is in the past) and `totalCount`. Because it selects every column, meeting details (including any meeting password that was stored) are returned to the caller **[Confirmed select; Inferred password presence]** (TD-EVT-14).

## Filters (`filters` object)

| Filter | Validation | Effect |
|---|---|---|
| _none / empty_ | — | Today's and upcoming dates (start ≥ now **or** end > now) with `status = 'live'` ([`src/modules/event/event.service.ts:151`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L151)) |
| `date {after, before}` | ISO date strings; both required | Dates overlapping the window |
| `startDate {after, before}` | ISO | Start inside the window (or, with `endDate`, overlap from `startDate.after` to `endDate.before`) |
| `endDate {after, before}` | ISO | End inside the window |
| `status[]` | `live`, `draft`, `inActive`, `archived` | Any of them. **If `status` is not given, `live` is added automatically** |
| `eventType[]` | `online`, `offline` | Any of them |
| `title` | any string | `ILIKE '%title%'` |
| `cohortIds[]` | UUID v4 each | Event has **any** of them in `metadata.cohortIds`, or legacy `metadata.cohortId` |
| `cohortId` (legacy, undeclared) | filtered to UUID v4 in code | Used only if `cohortIds` is absent |
| `createdBy` | UUID v4 | Occurrence created by that user |
| `attendanceMarked` (undeclared) | **none** | Matches `onlineDetails.attendanceMarked` |

`date` cannot be combined with `startDate`/`endDate` (`SearchDateValidationPipe`, [`src/common/pipes/event-validation.pipe.ts:313`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/pipes/event-validation.pipe.ts#L313)).

Paging: `limit` (default **1000**, no maximum) and `offset` (default 0), sorted by `eventRepetitionId` ([`src/modules/event/event.service.ts:165`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L165)). Sorting by ID gives stable pages but **not** date order — callers must sort by time themselves **[Confirmed]**.

## Behaviour to know

- **No results → `404 Event not found`**, not an empty list ([`src/modules/event/event.service.ts:182`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L182)). Apps must treat 404 as "nothing scheduled".
- `isEnded` uses the server clock at request time.
- Search ignores the caller: anyone can list any cohort's events. The caller's ID is only logged.

## Risk: the query text is built from request values (TD-EVT-01)

Every filter is pasted into the SQL string with `'${…}'` instead of being passed as a parameter. Most values are protected by validation (dates, enums, UUIDs), but these are not:

| Value | Why it is unprotected | Line |
|---|---|---|
| `title` | any string; a quote character ends the SQL string | [`src/modules/event/event.service.ts:241`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L241) |
| `limit`, `offset` | declared without validators and without type conversion | [`src/modules/event/event.service.ts:165`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L165) |
| `attendanceMarked` | not declared in the DTO, and `whitelist` is off, so it passes through untouched | [`src/modules/event/event.service.ts:287`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L287) |

Database errors are returned to the caller with the database's message (status 422, `AllExceptionsFilter`), which makes probing easier. **Confidence: High** for the code path, not exploited. Fix: use TypeORM's query builder or `$1` parameters, cap `limit`, declare `attendanceMarked` as a boolean.
