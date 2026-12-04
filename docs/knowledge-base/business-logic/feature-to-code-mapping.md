# Feature-to-code mapping

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Where each user-visible feature is implemented.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Feature | Endpoint | Controller | Service / helper | Status |
|---|---|---|---|---|
| Create one-off session | `POST event/v1/create` | [`src/modules/event/event.controller.ts:58`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L58) | `createEvent` → `createOfflineOrOnlineEvent` ([`src/modules/event/event.service.ts:1462`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1462)) | Works (private only) |
| Create repeating session | same | same | `createRecurringEvents` ([`src/modules/event/event.service.ts:1521`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1521)), `generateEventOccurrences` ([`src/modules/event/event.service.ts:1615`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1615)) | Works (daily/weekly) |
| Public session with registration | same | — | — | **Not implemented** (501) |
| Auto-create Zoom meeting | same | — | — | **Not implemented** (501) |
| List / search sessions | `POST event/v1/list` | [`src/modules/event/event.controller.ts:87`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L87) | `getEvents`, `createSearchQuery` | Works; SQL-building risk |
| Edit one date | `PATCH event/v1/:id` (`isMainEvent:false`) | [`src/modules/event/event.controller.ts:110`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L110) | `handleSpecificRecurrenceUpdate` | Works (future dates) |
| Edit series | same (`isMainEvent:true`) | same | `handleAllEventUpdate`, `updateRecurringEvents` | Weekly + end date only |
| Mark "attendance done" | same (`onlineDetails.attendanceMarked`) | same | `updateEvent` shortcut ([`src/modules/event/event.service.ts:314`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L314)) | Works, allowed on past dates |
| Archive (remove) session | same (`status: archived`) | same | update paths | Works; no delete endpoint |
| Multi-cohort events | create/list | — | `metadata.cohortIds`, entity hook, search clause ([`src/modules/event/event.service.ts:281`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L281)) | Works |
| Zoom attendance | `POST attendance/v1/markeventattendance` | `src/modules/attendance/attendance.controller.ts:26` | `AttendanceService`, `ZoomService` | Works for Zoom |
| Google Meet attendance | — | — | — | **Not implemented** |
| Register self as attendee | `POST attendees/v1/create` | `attendees.controller.ts:33` | `createAttendees` | Works (duplicates allowed) |
| Attendee list / update | `POST attendees/v1/list`, `PATCH attendees/v1` | — | `getAttendees`, `updateAttendees` | **Mostly stubbed** |
| Announce changes | — | — | `publishEvent` ([`src/modules/event/event.service.ts:1800`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1800)), `KafkaService` | Works; mismatches with reports |
| Role-based permissions | `role-permission/*` | `role-permission-mapping.controller.ts` | `PermissionMiddleware` | **Disabled** |
