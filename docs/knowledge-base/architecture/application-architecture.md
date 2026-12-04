# Application architecture

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How the code inside event-management-service is organised and how a request flows through it.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Layers

```mermaid
flowchart TB
  C[Controllers<br/>event, attendees, attendance, role-permission, app] --> P[Route-level pipes<br/>ValidationPipe + custom date pipes]
  P --> S[Services<br/>EventService, AttendeesService, AttendanceService]
  S --> R[(TypeORM repositories<br/>+ raw SQL for search)]
  S --> A[OnlineMeetingAdapter → ZoomService]
  S --> H[HttpService / axios<br/>user + attendance services]
  S --> K[KafkaService]
  F[AllExceptionsFilter] -.wraps.-> C
```

| Concern | How it is done | Evidence |
|---|---|---|
| Bootstrap | `NestFactory.create`, `enableCors()` with no options (any origin), prefix `event-service`, Swagger | [`src/main.ts:6-22`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L6-L22) |
| Configuration | `ConfigModule.forRoot({ isGlobal: true })` twice (second loads `kafka.config.ts`); no schema validation | `src/app.module.ts` **[Confirmed]** |
| Validation | **No global pipe.** Each route adds `ValidationPipe({ transform: true })` (no `whitelist`), plus custom pipes on create/search | [`src/modules/event/event.controller.ts:58`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L58) |
| Caller identity | `@GetUserId()` decodes the Bearer token with `jwt-decode` and returns `sub`; no signature check | [`src/common/decorators/userId.decorator.ts:20`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/decorators/userId.decorator.ts#L20) |
| Errors | `AllExceptionsFilter` on event and attendance routes; attendees routes catch errors themselves and answer 500 | [error-handling](../api/error-handling.md) |
| Database | TypeORM repositories; the event search is one hand-built SQL string | [`src/modules/event/event.service.ts:127`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L127) |
| Outbound HTTP | `@nestjs/axios` `HttpService`, no timeout configured **[Inferred]** (axios default is no timeout) | [`src/modules/attendance/attendance.service.ts:257`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L257) |
| Meeting providers | `OnlineMeetingAdapter` picks the adapter named by `ONLINE_MEETING_ADAPTER`; only `zoom` is registered | `src/online-meeting-adapters/onlineMeeting.adapter.ts` |
| Messaging | `KafkaService` creates the topic if missing, then publishes | [`src/kafka/kafka.service.ts:78`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/kafka/kafka.service.ts#L78) |
| Logging | Winston to `error.log` and `combined.log` files only (no console transport) | [logging-and-monitoring](../devops/logging-and-monitoring.md) |

## Where the logic lives

`event.service.ts` (~1,860 lines) contains creation, occurrence generation, search SQL, the full update decision tree, and Kafka publishing. Main entry points:

| Method | Line | Role |
|---|---|---|
| `createEvent` | [`src/modules/event/event.service.ts:73`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L73) | Entry for create; private-only rule |
| `getEvents` / `createSearchQuery` | [`src/modules/event/event.service.ts:127`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L127), [`src/modules/event/event.service.ts:192`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L192) | Search |
| `updateEvent` | [`src/modules/event/event.service.ts:302`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L302) | Entry for edits |
| `updateRecurringEvents` | [`src/modules/event/event.service.ts:398`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L398) | Decides how to change a series schedule |
| `handleAllEventUpdate` / `handleSpecificRecurrenceUpdate` | [`src/modules/event/event.service.ts:842`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L842), [`src/modules/event/event.service.ts:1172`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1172) | Series vs single-date edits |
| `createOfflineOrOnlineEvent` | [`src/modules/event/event.service.ts:1462`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1462) | Writes the three tables |
| `generateEventOccurrences` | [`src/modules/event/event.service.ts:1615`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1615) | Expands a repeat rule into dates |
| `publishEvent` | [`src/modules/event/event.service.ts:1800`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1800) | Kafka announcement (errors swallowed) |

## Unused or disabled parts

- `PermissionMiddleware` and the `RolePermission` module: the middleware line is commented out ([`src/app.module.ts:32`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/app.module.ts#L32)).
- `src/common/interceptors/sentry.interceptor.ts`: empty file. No Sentry package is installed.
- `src/common/utils/transformer/date.transformer.ts`: reads `TIMEZONE_OFFSET*` but nothing imports it **[Confirmed]**.
- `src/config/routeConfig.js`: not imported.
