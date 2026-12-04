# Test coverage and gaps

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** What the existing tests cover, their current state, and the most valuable missing tests.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Current state **[Confirmed by running `npx jest` on 2026-12-04]**

| Suite | Tests | Result |
|---|---|---|
| `src/modules/event/event.service.spec.ts` | 7 (cohort search clause, attendees never stored, metadata merge) | Pass |
| `src/modules/event/entities/eventDetail.entity.spec.ts` | 5 (`multiSession` flag) | Pass |
| `src/modules/event/event.controller.spec.ts` | 1 | **Fail** — test module lacks repository mocks |
| `src/modules/attendees/attendees.controller.spec.ts` | 1 | **Fail** — `AttendeesService` not provided |
| `src/app.controller.spec.ts` | — | **Does not compile** — calls `getHello()`, which the controller does not have (it has `getWelcome()`) |
| **Total** | **14** | 12 pass, 2 fail, 1 suite broken |

`test/app.e2e-spec.ts` is the NestJS skeleton. No workflow runs tests.

The passing tests were added with the 2026 multi-cohort change; everything else is untested.

## Gaps, in order of value

| # | Area | Why it matters | Suggested tests |
|---|---|---|---|
| 1 | `generateEventOccurrences` | Drives every recurring date | daily/weekly, intervals 1–3, end by date vs count, start day not in `daysOfWeek`, run with `TZ=UTC` and `TZ=Asia/Kolkata` |
| 2 | Attendance scoping | Decides present/absent | joined + in cohort, not joined, not in cohort, no cohorts, two cohorts, re-join |
| 3 | Validation pipes | Most user-facing errors | each rule in [event-creation-and-recurrence](../business-logic/event-creation-and-recurrence.md) |
| 4 | Update decision tree | Most complex code; deletes occurrences | single date vs series; moved start; changed weekdays |
| 5 | Search query | Security (TD-EVT-01) | after fixing, assert parameters are used for every filter |
| 6 | Kafka payloads | Contract with reports | snapshot of `EVENT_*` messages |
