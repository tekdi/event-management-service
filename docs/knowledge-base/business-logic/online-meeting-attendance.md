# Online meeting attendance

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How attendance is marked for an online (Zoom) session: inputs, matching rules, cohort scoping and the call to the attendance service.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Entry: `POST /event-service/attendance/v1/markeventattendance` → `AttendanceService.markAttendanceForMeetingParticipants` ([`src/modules/attendance/attendance.service.ts:59`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L59)).

## Request

| Field | Meaning |
|---|---|
| `eventRepetitionId` | The dated occurrence (UUID) |
| `meetingId` | Zoom meeting ID (or UUID for a specific past instance) |
| `markAttendanceBy` | `email` or `username` — which Zoom field to match on |
| `attendanceDate` | `yyyy-mm-dd`, passed to the attendance service |
| `scope` | Passed to the attendance service (for example `student`) **[Needs confirmation]** of allowed values |
| `tenantId` | Program UUID, sent as `tenantid` header downstream |

The `Authorization` header is required and forwarded downstream.

## Steps

```mermaid
sequenceDiagram
  participant C as Caller
  participant E as event-service
  participant Z as Zoom
  participant U as user-service
  participant A as attendance-service
  C->>E: markeventattendance
  E->>E: date exists, online, not archived, provider = ONLINE_MEETING_ADAPTER
  E->>Z: OAuth token, then participants (all pages)
  Z-->>E: participants with status in_meeting
  E->>U: user/v1/list by emails or usernames
  U-->>E: matching users
  E->>U: academicyears/list (active)
  loop each cohort, 3 at a time
    E->>U: cohortmember/list (active Learners, 1000 per page)
  end
  E->>E: member who joined = present, member who did not = absent
  loop 250 records at a time
    E->>A: api/v1/attendance/bulkAttendance (context=event, contextId=eventRepetitionId)
  end
  E-->>C: 201 merged results
```

1. **Check the date** — must exist, be online, not archived, and its provider must equal `ONLINE_MEETING_ADAPTER` (so Google Meet dates fail with `Event does not exist`) ([`src/modules/attendance/attendance.service.ts:59`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L59)).
2. **Get participants from Zoom**, keeping only rows with status `in_meeting` ([`src/online-meeting-adapters/zoom/zoom.adapter.ts:135`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L135)). If nobody joined, continue with an empty list (everyone will be absent) — added in the latest commit.
3. **Match to users** through the user service by email or username (case-insensitive).
4. **Find the cohorts** in `metadata.cohortIds` (or legacy `cohortId`).
5. **Get each cohort's active Learners** in the active academic year, 3 cohorts in parallel, 1,000 members per page, retrying 5xx up to 3 times ([`src/modules/attendance/attendance.service.ts:190`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L190)).
6. **Decide:** member who matched a participant → **present** with `duration`, `joinTime`, `leaveTime`; member who did not → **absent** (`autoMarked: true`, duration 0). Participants who are **not** in the cohorts are dropped.
7. **Send** to the attendance service in chunks of 250 ([`src/modules/attendance/attendance.service.ts:306`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L306)).

## Rules and edge cases **[Confirmed unless marked]**

| Case | Result |
|---|---|
| Joined for any length of time | **present** — there is no minimum. `idealTime` is stored on the event but never used (TD-EVT-07) |
| Joined, left and re-joined | Zoom returns one row per session; the last row for the user wins, so `duration` reflects one session only **[Inferred]** from the `Map` built in `buildCohortScopedAttendance` ([`src/modules/attendance/attendance.service.ts:355`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L355)) |
| Matched by `username` | Compares the Zoom **display name** with the platform username — breaks if people type their real name in Zoom |
| Event has **no cohorts** | No roster check: every matched participant is marked present and nobody is marked absent ([`src/modules/attendance/attendance.service.ts:180`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L180)) |
| No participants and no cohorts | 400 `No participants found for the meeting` |
| User is in two of the event's cohorts | Two records are sent for that user (the log counts unique users separately) |
| Only role `Learner` | Facilitators are never marked |
| A chunk fails half-way | Earlier chunks are already saved; the call returns an error (no rollback) |
| Attendance done flag | **Not set here.** The app must `PATCH` the date with `onlineDetails.attendanceMarked: true` |
| Running it twice | Same records sent again; whether the attendance service overwrites or duplicates is decided there **[Needs confirmation]** |

## Response

`201` with merged `{ totalCount, responses, errors }`. Note: the envelope is built as `APIResponse.success(res, message)` with the arguments in the wrong positions ([`src/modules/attendance/attendance.service.ts:234`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L234)), so `id` holds the results and `result` holds the message text (TD-EVT-09).

## Who triggers it

Not visible in this repository. Candidates: a button in the facilitator app (route is exposed at the front door), or the `pratham-microservice` cron jobs mentioned in this repository's docs (Q-EVT-01).
