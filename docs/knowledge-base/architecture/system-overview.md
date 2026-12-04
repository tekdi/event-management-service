# System overview

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Plain-language picture of what the event-management-service does and where it sits in the Pratham / Shiksha platform.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## In one sentence

The event-management-service is the **timetable** of the platform. It stores scheduled sessions (online classes on Zoom or Google Meet, in-person meetups) for one or more cohorts (batches). After an online Zoom session, it works out who joined and sends present/absent records to the attendance service.

## Why it exists

The user service knows people and cohorts, and the attendance service records present/absent. Neither knows that "Batch A has a Maths class every Monday at 4 pm". This service holds that schedule, gives every date its own ID, and turns a Zoom guest list into attendance.

## The three-layer data model

| Layer | Table | Meaning | Example |
|---|---|---|---|
| Event details | `EventDetails` | **What** the session is: title, online/offline, provider, meeting link, location, status, cohorts (`metadata.cohortIds`) | "Maths revision, online, Zoom, Batch A + B" |
| Event | `Events` | **How often**: recurring or not, repeat rule | "Weekly on Mon and Wed until 31 Mar" |
| Event repetition | `EventRepetition` | **One real date**: start, end, per-date meeting details, `attendanceMarked` | "Mon 5 Jan 16:00–17:00" |

Attendance, editing and listing all work on the **repetition** (one date). Editing one date of a series can give that date its own copy of the event details — see [event-updates](../business-logic/event-updates.md).

## Context diagram

```mermaid
flowchart LR
  App[Mobile / web apps] -->|Bearer token| GW[shiksha-middleware<br/>front door]
  GW -->|7 routes| EMS[event-management-service]
  EMS --> DB[(PostgreSQL<br/>event tables)]
  EMS -->|participants| Zoom[Zoom API]
  EMS -->|users, academic year, cohort members| US[user-microservice]
  EMS -->|bulk present/absent| ATT[attendance-microservice]
  EMS -->|EVENT_CREATED / UPDATED / DELETED| K[(Kafka event-topic)]
  K --> REP[shiksha-reports]
  PMS[pratham-microservice cron jobs] -.->|reads event list, per repository docs| EMS
```

The `pratham-microservice` link comes from this repository's own document `docs/multi-cohort-event-changes.md` (daily notification and auto-attendance jobs), not from code reviewed here **[Needs confirmation]** (Q-EVT-01).

## Main journeys

| Journey | Document |
|---|---|
| Create a one-off or repeating session | [event-creation-and-recurrence](../business-logic/event-creation-and-recurrence.md) |
| List / search sessions | [event-search](../business-logic/event-search.md) |
| Edit one date, or the whole series | [event-updates](../business-logic/event-updates.md) |
| Attach users to an event | [event-attendees](../business-logic/event-attendees.md) |
| Mark attendance from Zoom | [online-meeting-attendance](../business-logic/online-meeting-attendance.md) |

## What it does not do

- **Check logins or roles itself.** It decodes the token only to read the caller's user ID; the front door verifies the token **[Confirmed]**.
- Public (open-registration) events → `501 Public events not implemented!` ([`src/modules/event/event.service.ts:104`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L104)).
- Create meetings: you must paste an existing link (`isMeetingNew: false`) ([`src/modules/event/event.service.ts:1475`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1475)).
- Attendance for Google Meet or in-person sessions: only a Zoom adapter exists.
- Delete an event: there is no delete endpoint; set `status` to `archived` instead **[Confirmed]**.
- Send notifications or reminders **[Inferred]** (no notification calls in `src/`).
