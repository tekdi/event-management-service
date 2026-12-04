# Service-to-table mapping

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Which code reads and writes each table.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Table | Read by | Written by |
|---|---|---|
| `EventDetails` | `EventService.getEvents` (raw SQL join), `updateEvent`, `getEventDetails`; `AttendanceService` (provider, metadata) | `createEventDetailDB` ([`src/modules/event/event.service.ts:1328`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1328)), update paths (copy-on-edit), `deleteEventDetail` (create clean-up) |
| `Events` | `findEventById`, update paths | `createEventDB` ([`src/modules/event/event.service.ts:1361`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1361)), `updateEventRepetitionPattern`, `deleteEvent` (create clean-up) |
| `EventRepetition` | search, `updateEvent`, `getRecurrenceRecords`, `AttendanceService` | `createEventRepetitionDB` ([`src/modules/event/event.service.ts:1401`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1401)), bulk insert in `createRecurringEvents` ([`src/modules/event/event.service.ts:1521`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1521)), `removeEventsMoreThanOrEqualToDate` ([`src/modules/event/event.service.ts:722`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L722)), delete-and-recreate on schedule change |
| `EventAttendees` | `AttendeesService.getAttendees` (by user only) | `saveattendessRecord`, `deleteEventAttendees`, `deleteUserAttendees` |
| `Users` (not owned) | `AttendeesService.getAttendees` raw SQL | — |
| `RolePermission` | `RolePermissionService.getPermission*` | role-permission create/update/delete |

Other services never read these tables directly; they use the API or the Kafka messages **[Inferred]** (no shared-database access found in the other Pratham repositories reviewed).
