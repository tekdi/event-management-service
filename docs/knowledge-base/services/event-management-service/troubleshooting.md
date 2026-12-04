# Troubleshooting

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Symptoms specific to event-management-service and what to check first.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| Symptom | Likely cause | Check |
|---|---|---|
| App crashes at start with `Cannot read properties of undefined (reading 'trim')` | `USER_SERVICE`, `ATTENDANCE_SERVICE`, `ONLINE_MEETING_ADAPTER` or a `ZOOM_*` value missing | Configuration secret |
| Every create/list/update → `Timezone not provided` | `TIMEZONE` missing | Secret |
| Updates fail with `Event creation limit unavailable` | `EVENT_CREATION_LIMIT` missing/0 — it is checked on updates too | Secret |
| App shows "no sessions" but there are some | Search returns **404** when empty; or filters exclude non-`live` status | Request body; status filter |
| Session appears at the wrong hour | Request time not in UTC, or `TIMEZONE` wrong for the region | Body ends with `Z`; secret |
| Repeating event fails `Event End time does not match…` | `endCondition.value` time ≠ event end time | Body |
| Cannot edit a session | Date already started (past) or event archived | `startDateTime`, `status` |
| Mark attendance → `Event does not exist` | Offline/archived date, or provider is GoogleMeet while adapter is `zoom` | `EventDetails.onlineProvider` |
| Mark attendance → everyone absent | Participants matched by username but Zoom display names differ; or wrong `meetingId` instance | Use `email`; Zoom participant report |
| Mark attendance → 500 `Something went wrong in getting users` | user service down or rejected the forwarded token | user service logs |
| Reports not showing new sessions | `KAFKA_ENABLED` not `true`, wrong `KAFKA_TOPIC`, or publish failed silently | Startup log "Kafka producer initialized"; reports consumer logs |
| No logs in `kubectl logs` | Logger writes to files inside the container only | `kubectl exec … cat combined.log` (see [logging-and-monitoring](../../devops/logging-and-monitoring.md)) |
