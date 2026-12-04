# Glossary

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Plain-language meaning of terms used in this knowledge base and in the event-management-service code.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Term | Meaning |
|---|---|
| Event | A scheduled session. In the code, `Events` is the **series** (repeat rule) |
| Event details | `EventDetails`: what the session is (title, online/offline, link, location, cohorts, status) |
| Event repetition / occurrence | `EventRepetition`: **one dated instance** of a session; its ID is what attendance and edits use |
| Recurring | Repeats on a rule (daily or weekly) |
| Recurrence pattern | The repeat rule: `frequency`, `interval`, `daysOfWeek`, `endCondition` |
| End condition | When a series stops: on a date (`endDate`) or after N dates (`occurrences`) |
| Main event (`isMainEvent`) | In an edit, `true` = apply to this and following dates; `false` = this date only |
| Restricted / private event | `isRestricted: true` — only for its cohorts. The only kind supported |
| Public event | Open registration with registration dates. Not implemented |
| Cohort | A batch / class of learners in the user service; stored on events as `metadata.cohortIds` |
| Multi-session | `metadata.multiSession = true` when an event belongs to more than one cohort |
| Online provider | `Zoom` or `GoogleMeet` |
| Meeting adapter | Code that talks to a meeting provider; only Zoom exists (`ONLINE_MEETING_ADAPTER`) |
| `isMeetingNew` | `true` would ask the service to create a meeting (not implemented); `false` = use the link given |
| `attendanceMarked` | Flag on a date's `onlineDetails` saying attendance is done; set by the app |
| `idealTime` | Stored number, intended as expected minutes **[Inferred]**; not used by any rule |
| Archived | `status: archived` — the event is effectively deleted and cannot be edited |
| Front door / gateway | shiksha-middleware, which verifies tokens and forwards allowed routes |
| Context / contextId | How the attendance service links a record to something: here `context = event`, `contextId = eventRepetitionId` |
| Bulk attendance | Attendance service endpoint that saves many present/absent records at once |
| Kafka topic | Named message channel; this service publishes to `event-topic` by default |
| Tenant | A program (e.g. Pratham's program) in the multi-program platform; sent as `tenantid` |
| `sub` | The user ID inside a login token |
