# Migrations

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How database changes are (and are not) managed for event-management-service.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Current state **[Confirmed]**

- No migration files, no `migrations` setting, no TypeORM CLI script in `package.json`.
- `synchronize` is not enabled, so starting the service never changes the schema.
- On `main` there has never been a migration folder. One SQL file exists only on the **`performance`** branch: `migrations/001_add_performance_indexes.sql` (commit `70d9368`, 2026-02-24), never merged **[Confirmed]**.

### The unmerged `performance` branch index file

It creates ~25 indexes on `Events`, `EventRepetition`, `EventAttendees` and the role table. **As written it would fail part-way** **[Confirmed by reading]**: it names columns `eventRepetitionStartDateTime` / `eventRepetitionEndDateTime` (the entity columns are `startDateTime` / `endDateTime`) and tables `"EventDetail"` and `"RolePermissionMapping"` (the entities are `"EventDetails"` and `"RolePermission"`). Whether any of it was run anywhere is Q-EVT-03.

## Changes known to have been applied by hand

| Change | Source | Status |
|---|---|---|
| Backfill `metadata.cohortIds` from `metadata.cohortId` on existing `EventDetails` rows (idempotent `UPDATE … WHERE metadata ? 'cohortId' AND NOT metadata ? 'cohortIds'`) | `docs/multi-cohort-event-changes.md` §3.1 | "you are running this" — **[Needs confirmation]** per environment |
| GIN index `idx_eventdetails_metadata_gin` | same, §1.3 | **[Needs confirmation]** per environment |

## Recommendation

Capture the current production schema as a baseline migration (or SQL file in the repo), then put future changes in versioned files. Never run either the backfill or the index from documentation without the team's go-ahead and a backup.
