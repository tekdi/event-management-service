# Entity-relationship diagram

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Relationships between the event-management-service tables, as declared in the TypeORM entities.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

```mermaid
erDiagram
  EventDetails ||--o| Events : "eventDetailId (1:1)"
  Events ||--o{ EventRepetition : "eventId"
  EventDetails ||--o{ EventRepetition : "eventDetailId"
  Events ||..o{ EventAttendees : "eventId (no FK declared)"
  EventRepetition ||..o{ EventAttendees : "eventRepetitionId (no FK declared)"

  EventDetails {
    uuid eventDetailId PK
    varchar title
    varchar shortDescription
    text description
    varchar eventType "online | offline"
    boolean isRestricted
    varchar location
    float8 longitude
    float8 latitude
    varchar onlineProvider "Zoom | GoogleMeet"
    jsonb meetingDetails
    jsonb recordings
    varchar status "live | draft | inActive | archived"
    text_array attendees "always null now"
    int maxAttendees
    int idealTime
    jsonb metadata "cohortIds, multiSession"
    uuid createdBy
    uuid updatedBy
  }
  Events {
    uuid eventId PK
    uuid eventDetailId FK
    boolean isRecurring
    jsonb recurrencePattern
    timestamptz recurrenceEndDate
    boolean autoEnroll
    timestamptz registrationStartDate
    timestamptz registrationEndDate
  }
  EventRepetition {
    uuid eventRepetitionId PK
    uuid eventId FK
    uuid eventDetailId FK
    timestamptz startDateTime
    timestamptz endDateTime
    jsonb onlineDetails "link, attendanceMarked"
    jsonb erMetaData
  }
  EventAttendees {
    uuid eventAttendeesId PK
    uuid userId
    uuid eventId
    uuid eventRepetitionId
    boolean isAttended
    jsonb joinedLeftHistory
    int duration
    varchar status
  }
  RolePermission {
    uuid rolePermissionId PK
    varchar roleTitle
    varchar module
    varchar requestType
    varchar apiPath
  }
```

## Notes

- `EventRepetition` → `Events` and → `EventDetails` are declared `onDelete: 'CASCADE'` ([`src/modules/event/entities/eventRepetition.entity.ts:65`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/entities/eventRepetition.entity.ts#L65)). Whether the database has these foreign keys is not provable from Git **[Needs confirmation]** (Q-EVT-03).
- `Events.eventDetailId` → `EventDetails` is declared one-to-one with cascade ([`src/modules/event/entities/event.entity.ts:68`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/entities/event.entity.ts#L68)).
- `EventAttendees` has no relation decorators; links are by ID only.
- `RolePermission` stands alone. `userId` columns everywhere point to the **user service**; there is no foreign key across services.
- An edited single date may point to a **different** `EventDetails` row than its series (copy made on edit) — so "event details of a date" must be read through `EventRepetition.eventDetailId`, not through `Events`.
