# Logging and monitoring

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Where the service writes logs, what it logs, and what monitoring exists.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Logs **[Confirmed]** (`src/common/logger/logger.util.ts`)

- Winston with **two file transports only**: `error.log` (errors) and `combined.log` (everything), written in the container's working directory (`/app`).
- **No console transport**, so business logs do not appear in `kubectl logs`; only NestJS's own start-up messages, the Kafka logger and a `console.log` from the Zoom adapter do.
- Files are lost whenever the pod restarts and grow without rotation.
- Format: JSON lines `{timestamp, context (API id), user (user ID), level, message, error}`.

To read them today: `kubectl exec deploy/eventmanagement -n <ns> -- tail -n 200 combined.log` **[Inferred]**.

## What is logged that needs care

| Item | Where |
|---|---|
| Zoom configuration at every start: account ID, client ID ("username"), URLs; password masked | [`src/online-meeting-adapters/zoom/zoom.adapter.ts:38`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/online-meeting-adapters/zoom/zoom.adapter.ts#L38) |
| Full response bodies from the user and attendance services on errors — may contain names or emails | [`src/modules/attendance/attendance.service.ts:286`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L286) and nearby |
| Request URL and method on errors | exception filter |

## Monitoring

No metrics, tracing or error-reporting is wired (`sentry.interceptor.ts` is empty, no Sentry package). No health endpoint beyond `GET /event-service` returning a welcome string. Dashboards and alerts, if any, are outside the repository (Q-EVT-14).
