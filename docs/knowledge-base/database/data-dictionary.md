# Data dictionary — event-management-service

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Tables and columns as declared by the TypeORM entities. The live schema is not in Git (no migrations, no `synchronize`); types, NOT NULL, defaults and indexes must be verified against a schema dump.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

"Nullable" reflects the entity: **Yes** = `nullable: true`, **No** = not nullable (TypeORM default), **—** = primary key. One PostgreSQL database (`POSTGRES_*` settings). Entities are loaded with `autoLoadEntities` ([`src/common/database-modules.ts:21`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/database-modules.ts#L21)).

## `EventAttendees` (entity `EventAttendees`)

Source: [`src/modules/attendees/entity/attendees.entity.ts:13`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/entity/attendees.entity.ts#L13)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `eventAttendeesId` | `uuid` | — | Primary key, generated |
| `userId` | `uuid` | No |  |
| `eventId` | `uuid` | Yes |  |
| `eventRepetitionId` | `uuid` | Yes |  |
| `isAttended` | _not declared_ (TS `boolean \| null`) | Yes | default null |
| `joinedLeftHistory` | `jsonb` | Yes |  |
| `duration` | `int` | No | default 0 |
| `status` | `varchar` | Yes |  |
| `enrolledAt` | `timestamptz` | Yes |  |
| `enrolledBy` | `uuid` | Yes |  |
| `updatedAt` | `timestamptz` | No | set on update |
| `updatedBy` | `uuid` | Yes |  |

## `Events` (entity `Events`)

Source: [`src/modules/event/entities/event.entity.ts:14`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/entities/event.entity.ts#L14)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `eventId` | `uuid` | — | Primary key, generated |
| `isRecurring` | `boolean` | No | default false |
| `recurrenceEndDate` | `timestamptz` | No |  |
| `recurrencePattern` | `jsonb` | No | frequency, interval, daysOfWeek, endCondition {type, value}; `{}` for one-off events |
| `createdAt` | `timestamptz` | No | default 'CURRENT_TIMESTAMP'; set on insert |
| `updatedAt` | `timestamptz` | No | default 'CURRENT_TIMESTAMP'; set on update |
| `autoEnroll` | `boolean` | No | default false |
| `registrationStartDate` | `timestamptz` | Yes |  |
| `registrationEndDate` | `timestamptz` | Yes |  |
| `createdBy` | `uuid` | Yes |  |
| `updatedBy` | `uuid` | Yes |  |
| `eventDetailId` | `uuid` | No |  |
| `eventDetail` | _not declared_ (TS `EventDetail`) | No |  |

## `EventDetails` (entity `EventDetail`)

Source: [`src/modules/event/entities/eventDetail.entity.ts:15`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/entities/eventDetail.entity.ts#L15)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `eventDetailId` | `uuid` | — | Primary key, generated |
| `title` | `varchar` | No | length 255 |
| `shortDescription` | `varchar` | No | length 255 |
| `eventType` | `varchar` | No | length 255; values in code: online, offline |
| `isRestricted` | `boolean` | No | default false |
| `location` | `varchar` | Yes | length 255 |
| `longitude` | `double precision` | Yes |  |
| `latitude` | `double precision` | Yes |  |
| `onlineProvider` | `varchar` | Yes | length 255 |
| `maxAttendees` | `int` | No | default 0 |
| `recordings` | `jsonb` | No |  |
| `status` | `varchar` | No | length 255; values in DTOs: live, draft, inActive, archived |
| `description` | `text` | No |  |
| `attendees` | `text array` | No | always written as `null` since multi-cohort support (`event.service.ts:1347`) although declared NOT NULL — see Q-EVT-03 |
| `createdAt` | `timestamptz` | No | default 'CURRENT_TIMESTAMP'; set on insert |
| `updatedAt` | `timestamptz` | No | default 'CURRENT_TIMESTAMP'; set on update |
| `meetingDetails` | `jsonb` | Yes | meeting URL, ID and (optional) **meeting password** as sent |
| `createdBy` | `uuid` | Yes |  |
| `updatedBy` | `uuid` | Yes |  |
| `idealTime` | `int` | Yes |  |
| `metadata` | `jsonb` | Yes | holds `cohortIds` (array) and legacy `cohortId`; `multiSession` recomputed on every insert/update by a `@BeforeInsert/@BeforeUpdate` hook |

## `EventRepetition` (entity `EventRepetition`)

Source: [`src/modules/event/entities/eventRepetition.entity.ts:13`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/entities/eventRepetition.entity.ts#L13)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `eventRepetitionId` | `uuid` | — | Primary key, generated |
| `eventId` | `uuid` | Yes |  |
| `eventDetailId` | `uuid` | Yes |  |
| `onlineDetails` | `jsonb` | Yes | per-occurrence copy of meeting details plus `occurrenceId`, `attendanceMarked` |
| `erMetaData` | `jsonb` | Yes |  |
| `startDateTime` | `timestamptz` | Yes | default "timezone('utc', now())" |
| `endDateTime` | `timestamptz` | Yes | default "timezone('utc', now())" |
| `createdAt` | `timestamptz` | Yes | default "timezone('utc', now())" |
| `updatedAt` | `timestamptz` | Yes | default "timezone('utc', now())" |
| `createdBy` | `uuid` | Yes |  |
| `updatedBy` | `uuid` | Yes |  |
| `event` | _not declared_ (TS `Events`) | No |  |
| `eventDetail` | _not declared_ (TS `EventDetail`) | No |  |

## `RolePermission` (entity `RolePermission`)

Source: [`src/modules/permissionRbac/rolePermissionMapping/entities/rolePermissionMapping.ts:9`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/entities/rolePermissionMapping.ts#L9)

| Column | Declared type | Nullable | Notes |
|---|---|---|---|
| `rolePermissionId` | `uuid` | — | Primary key, generated |
| `roleTitle` | _not declared_ (TS `string`) | No |  |
| `module` | _not declared_ (TS `string`) | No |  |
| `requestType` | _not declared_ (TS `string`) | No |  |
| `apiPath` | _not declared_ (TS `string`) | No |  |
| `createdBy` | `uuid` | No |  |
| `updatedBy` | `uuid` | No |  |
| `createdAt` | `timestamptz` | No | default "now()"; set on insert |
| `updatedAt` | `timestamptz` | No | default "now()"; set on update |

