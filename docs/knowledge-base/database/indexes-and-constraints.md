# Indexes and constraints

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Indexes, keys and constraints declared in code, and what must be checked in the live database.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Declared in the entities **[Confirmed]**

| Table | Primary key | Other declared rules |
|---|---|---|
| `EventDetails` | `eventDetailId` (uuid, generated) | `title`, `shortDescription`, `eventType`, `status` varchar(255) NOT NULL; `description` text NOT NULL; `recordings` jsonb NOT NULL; `attendees` text[] NOT NULL |
| `Events` | `eventId` | `recurrencePattern` jsonb NOT NULL; `eventDetailId` uuid NOT NULL; `recurrenceEndDate` declared without `nullable` |
| `EventRepetition` | `eventRepetitionId` | everything nullable; `startDateTime`/`endDateTime` default `timezone('utc', now())` |
| `EventAttendees` | `eventAttendeesId` | `userId` NOT NULL; `duration` int default 0 |
| `RolePermission` | `rolePermissionId` | all columns NOT NULL |

**No `@Index` and no `@Unique` anywhere in `src/` [Confirmed].** Nothing stops the same user being attached to the same event twice (the code check is also commented out — TD-EVT-10).

## Conflicts between entities and code **[Confirmed in code; live effect Needs confirmation]**

| Column | Entity says | Code writes | If the database matches the entity |
|---|---|---|---|
| `EventDetails.attendees` | NOT NULL | always `null` ([`src/modules/event/event.service.ts:1347`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1347)) | every create would fail — it does not in practice, so the live column is probably nullable **[Inferred]** |
| `EventDetails.recordings` | NOT NULL | `null` for offline events ([`src/modules/event/event.service.ts:1467`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1467)) | offline create would fail |
| `Events.recurrenceEndDate` | NOT NULL (no `nullable`) | never set (line commented out) | every create would fail |

These strongly suggest the live schema differs from the entities. A schema dump is needed (Q-EVT-03).

## Known manual index

The repository's own change note gives this index for the cohort filter and says it is run by hand (`docs/multi-cohort-event-changes.md` §1.3):

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_eventdetails_metadata_gin
  ON "EventDetails" USING GIN (metadata jsonb_path_ops);
```

Note: `jsonb_path_ops` supports `@>` but **not** the `?|` operator that the search uses (`metadata->'cohortIds' ?| array[...]`, [`src/modules/event/event.service.ts:281`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L281)), so the index may not help that query **[Inferred]** — worth checking with `EXPLAIN` in a non-production copy. Whether it exists in each environment is Q-EVT-03.

## Indexes worth confirming

Search filters and sorts on `EventRepetition.startDateTime`, `endDateTime`, `eventDetailId`, `eventId`, `createdBy` and `EventDetails.status`, `eventType`. None is declared in code. Recommended check: `\d "EventRepetition"` and `\d "EventDetails"` in each environment.
