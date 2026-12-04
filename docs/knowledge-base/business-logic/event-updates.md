# Event updates

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How `PATCH /event/v1/:id` edits one date or a whole series, and the rules and side effects involved.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Entry: `EventController.updateEvent` → `EventService.updateEvent` ([`src/modules/event/event.service.ts:302`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L302)). The `:id` is an **event repetition ID** (one date).

## Checks before any change **[Confirmed]**

| # | Check | Error |
|---|---|---|
| 1 | Body not empty | `Invalid request body` |
| 2 | `TIMEZONE` set; `EVENT_CREATION_LIMIT` > 0 | 400 |
| 3 | **Attendance-flag shortcut:** if `onlineDetails.attendanceMarked` is true, only `isMainEvent`, `onlineDetails`, `updatedBy` may be sent, and the date may be in the past ([`src/modules/event/event.service.ts:314`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L314)) | `Invalid keys provided: …` |
| 4 | Otherwise the date must **start in the future** — past dates cannot be edited ([`src/modules/event/event.service.ts:330`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L330)) | `Event not found` |
| 5 | Event details not `archived` ([`src/modules/event/event.service.ts:346`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L346)) | `Cannot Edit archived events` |
| 6 | For a non-recurring event, `isMainEvent` must be `true` | `CANNOT_PASS_MAIN_EVENT_FALSE` |
| 7 | `eventType` cannot change; location fields only for offline; `onlineDetails` only for online (`isInvalidUpdate`, [`src/modules/event/event.service.ts:1297`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1297)) | 400 |

## Two kinds of edit

| `isMainEvent` | Meaning | Handler |
|---|---|---|
| `false` | **This date only** | `handleSpecificRecurrenceUpdate` ([`src/modules/event/event.service.ts:1172`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1172)) |
| `true` | **This date and all following dates** of the series (or the single event) | `handleAllEventUpdate` ([`src/modules/event/event.service.ts:842`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L842)) |

### This date only

- New start/end: re-checked with the create date rules, then saved on the repetition.
- Changing title, location, status, cohorts (`metadata`) or meeting details for one date: the service **copies the event details into a new `EventDetails` row** and points this date at it (copy-on-edit). If the date already has its own copy, that copy is updated in place.
- `metadata` is **merged** (not replaced) since the multi-cohort change (`restoreMergedMetadata`, [`src/modules/event/event.service.ts:1284`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1284)).
- `onlineDetails` / `erMetaData` are merged into the date's own JSON.

### This date and following (series)

Changing times or the repeat rule goes through `updateRecurringEvents` ([`src/modules/event/event.service.ts:398`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L398)):

| Situation | What happens |
|---|---|
| New rule uses `daily` | **501 `Daily frequency is not implemented yet`** ([`src/modules/event/event.service.ts:404`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L404)) |
| End condition by `occurrences` | **501** ([`src/modules/event/event.service.ts:412`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L412)) |
| New or old end date already passed | 400 |
| Same weekdays, only the end date moves | Dates are added or removed at the end (`editThisAndFollowingEvents`) |
| Start moved earlier but still in the future | **All dates deleted and regenerated** (`deleteOldAndRecreateNewEvents`, [`src/modules/event/event.service.ts:593`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L593)) |
| Different weekdays / interval | The old series is ended at the edited date; a **new `Events` + `EventDetails`** is created for the rest |

Other fields (title, status, location, meeting link, cohorts) are applied to the series' details for the remaining dates (`updateEventDetailsForRecurringEvents`, [`src/modules/event/event.service.ts:1011`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1011)).

## Side effects to be aware of

- **Regenerated dates get new IDs.** Attendance in the attendance service is keyed by the old `eventRepetitionId`, and apps may hold the old IDs. Deleted dates are not announced individually **[Inferred]** (TD-EVT-12).
- **Archiving = deleting.** Setting `status: archived` is the only way to remove an event; after that it cannot be edited.
- The update copies body fields onto the entity with `Object.assign(existingEventDetails, updateBody)` (e.g. [`src/modules/event/event.service.ts:1206`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1206)); fields not in the DTO still pass because `whitelist` is off (TD-EVT-24).
- One `EVENT_UPDATED` message is published per call with the series' current rows.
- No transaction: a failure in the middle can leave a series partly changed.
