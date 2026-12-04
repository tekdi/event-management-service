# Database overview

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** What the event-management-service stores, where, and how the schema is managed.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Item | Value |
|---|---|
| Engine | PostgreSQL, one database (`POSTGRES_*` settings) |
| Access | TypeORM 0.3 repositories; `autoLoadEntities: true`; **no `synchronize`**, **no migrations** in the repository **[Confirmed]** |
| Session time zone | `extra.timezone: 'Z'` (UTC) ([`src/common/database-modules.ts:16`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/database-modules.ts#L16)) |
| Tables | `EventDetails`, `Events`, `EventRepetition`, `EventAttendees`, `RolePermission` (all `public` schema, quoted mixed-case names) |
| Also read | `"Users"` — queried by attendee list-by-user, but **no entity in this service declares it** ([`src/modules/attendees/attendees.service.ts:136`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L136)) **[Confirmed]** |

## How the tables fit

| Table | One row per | Written by | Read by |
|---|---|---|---|
| `EventDetails` | Set of event details (what / where / cohorts). A series normally shares one; an edited single date can get its own copy | create, update | search, attendance |
| `Events` | Series or one-off event (repeat rule) | create, update | update |
| `EventRepetition` | Dated occurrence | create, update (delete + recreate on schedule change) | search, update, attendance |
| `EventAttendees` | User attached to an event | attendees create, delete | attendees list (by user) |
| `RolePermission` | Role → API path → allowed methods | role-permission endpoints | disabled middleware |

## Schema management

The schema lives only in the database. TypeORM does not create or alter tables (`synchronize` not set) and there is no migration folder. The repository's own document says the same: schema changes, such as the 2026 GIN index on `EventDetails.metadata`, are run by hand against the database (`docs/multi-cohort-event-changes.md` §1.3, §3.3). The live schema may differ from the entities — see [indexes-and-constraints](indexes-and-constraints.md) and Q-EVT-03.

## Key data facts

- **Cohorts** are stored inside `EventDetails.metadata` as `cohortIds` (array). Older rows may only have `cohortId` (single value). The search query and the attendance flow read both **[Confirmed]**.
- `metadata.multiSession` is recalculated on every insert/update (`true` when more than one cohort) by an entity hook ([`src/modules/event/entities/eventDetail.entity.ts:89`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/entities/eventDetail.entity.ts#L89)).
- **Meeting details** (link, ID, optional password) are stored twice: on `EventDetails.meetingDetails` and on each `EventRepetition.onlineDetails`.
- `EventRepetition.onlineDetails.attendanceMarked` is the "attendance done" flag. It is set by the app through the update endpoint, **not** by the attendance flow **[Confirmed]**.
- Times are `timestamptz`; the API requires UTC strings ending in `Z`.
- Attendance records themselves live in the **attendance service**, keyed by `contextId = eventRepetitionId`, `context = event`.
