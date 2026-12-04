# Technical debt and risk register

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** First-pass, evidence-based register of risks in event-management-service. Nothing was exploited; Medium/Low-confidence items need verification in a non-production environment.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Severity:** Critical · High · Medium · Low. **Confidence:** High (code path unambiguous) · Medium (depends on configuration or upstream controls) · Low (needs investigation). IDs use the prefix `TD-EVT-`.

The shiksha-middleware front door verifies login tokens for the 7 exposed endpoints but does not check roles. Severities below take that into account.

## Summary

| ID | Title | Area | Severity | Confidence |
|---|---|---|---|---|
| TD-EVT-01 | Search builds SQL from request values | Security | High | Medium |
| TD-EVT-02 | No role checks; token only decoded | Security | High | High |
| TD-EVT-03 | Internal endpoints have no protection at all | Security | Medium | Medium |
| TD-EVT-04 | Kafka messages mismatched with shiksha-reports | Integration | High | High |
| TD-EVT-05 | Kafka client ID defaults to `tracking-service` | Operability | Low | High |
| TD-EVT-06 | Failed announcements are silently dropped | Integration | Medium | High |
| TD-EVT-07 | Attendance rule: any join counts as present | Business logic | Medium | High |
| TD-EVT-08 | Attendance send is not atomic and does not set the flag | Data integrity | Medium | Medium |
| TD-EVT-09 | Mark-attendance success envelope has swapped fields | Correctness | Low | High |
| TD-EVT-10 | Attendees module mostly stubbed | Functionality | Medium | High |
| TD-EVT-11 | Front-door route list does not match the service | Integration | Low | High |
| TD-EVT-12 | Multi-table writes without transactions; occurrence IDs change | Data integrity | Medium | Medium |
| TD-EVT-13 | Series edits only for weekly + end date | Functionality | Medium | High |
| TD-EVT-14 | Meeting passwords stored and returned by search | Privacy / security | Medium | Medium |
| TD-EVT-15 | Search returns up to 1,000 wide rows; 404 when empty | Performance / API | Medium | High |
| TD-EVT-16 | Schema not managed in the repository | Maintainability | Medium | High |
| TD-EVT-17 | Logs only in files inside the container | Operability | Medium | High |
| TD-EVT-18 | Missing settings fail late or with unclear errors | Operability | Low | High |
| TD-EVT-19 | Repeat-rule expansion depends on the server's time zone | Correctness | Medium | Low |
| TD-EVT-20 | Two production deploy paths; tag push deploys immediately | Delivery | High | Medium |
| TD-EVT-21 | Container image built for development | Delivery / security | Medium | High |
| TD-EVT-22 | Tests failing and not run in CI | Quality | High | High |
| TD-EVT-23 | Vulnerable and ageing dependencies | Security | Medium | High |
| TD-EVT-24 | Update copies any body field onto the entity | Data integrity | Medium | Medium |
| TD-EVT-25 | No timeouts on outbound HTTP calls | Reliability | Medium | Medium |
| TD-EVT-26 | Maintainability | Maintainability | Low | High |

## Details

### TD-EVT-01 — Search builds SQL from request values
- **Evidence:** `createSearchQuery` and `getEvents` paste filters into the SQL text. Unprotected: `title` (any string, [`src/modules/event/event.service.ts:241`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L241)), `limit`/`offset` (no validators, [`src/modules/event/event.service.ts:165`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L165)), `attendanceMarked` (undeclared, passes because `whitelist` is off, [`src/modules/event/event.service.ts:287`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L287)). Database errors are returned to the caller (422 with the database message). Exposed through the front door.
- **Impact:** A crafted search could read or change data it should not. Confidence Medium: not exploited; needs a safe local test.
- **Next:** Use query-builder parameters; validate `limit`/`offset` as bounded integers; declare `attendanceMarked`; return a generic message on database errors.

### TD-EVT-02 — No role checks; token only decoded
- **Evidence:** `@GetUserId` uses `jwt-decode` ([`src/common/decorators/userId.decorator.ts:20`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/decorators/userId.decorator.ts#L20)); `PermissionMiddleware` commented out ([`src/app.module.ts:32`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/app.module.ts#L32)); the front door has no role checks on Pratham `main`.
- **Impact:** Any logged-in user, including a learner, can create, edit or archive any session and trigger attendance marking for any date.
- **Next:** Decide roles per endpoint (Q-EVT-02); enforce at the front door or with a Nest guard here.

### TD-EVT-03 — Internal endpoints have no protection at all
- **Evidence:** Role-permission CRUD and attendee list/update/delete need no token; other endpoints accept any unsigned token. Swagger UI is enabled. Reachable by anything inside the cluster network.
- **Impact:** Lateral access from any compromised pod; anyone can rewrite the `RolePermission` table.
- **Next:** Network policy so only the front door reaches port 3000; verify tokens here (defence in depth); remove unused endpoints.

### TD-EVT-04 — Kafka messages mismatched with shiksha-reports
- **Evidence:** Attendee changes use the same `EVENT_*` names on the same topic ([`src/modules/attendees/attendees.service.ts:428`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L428)); `EVENT_DELETED` carries `eventId` but reports deletes by `eventRepetitionId` (`shiksha-reports/src/handlers/event.handler.ts:101`).
- **Impact:** Reports logs validation failures for attendee messages; event deletions never reach reports; regenerated dates are not announced individually.
- **Next:** Separate `ATTENDEE_*` types (or topic); align the delete payload; announce removed occurrences.

### TD-EVT-05 — Kafka client ID defaults to `tracking-service`
- **Evidence:** [`src/kafka/kafka.service.ts:17`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/kafka/kafka.service.ts#L17); log text says "Tracking … event published".
- **Impact:** Confusing broker metrics and debugging across services.
- **Next:** Default to `event-service`; set `KAFKA_CLIENT_ID` per environment.

### TD-EVT-06 — Failed announcements are silently dropped
- **Evidence:** `publishEvent` ends in `catch { /* Handle/log error silently */ }` ([`src/modules/event/event.service.ts:1844`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1844)); no retry or outbox.
- **Impact:** Reports and other consumers drift from the event database without any trace.
- **Next:** Log failures; consider an outbox table with a retry job.

### TD-EVT-07 — Attendance rule: any join counts as present
- **Evidence:** No minimum duration; `idealTime` stored but unused; re-joins keep only the last session's duration **[Inferred]** ([`src/modules/attendance/attendance.service.ts:355`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L355)); username matching uses the Zoom display name; events without cohorts mark every matched participant present ([`src/modules/attendance/attendance.service.ts:180`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L180)).
- **Impact:** Attendance can be overstated; durations understated; facilitators never marked (Learner only).
- **Next:** Agree the rule (Q-EVT-07); sum durations per user; prefer email matching.

### TD-EVT-08 — Attendance send is not atomic and does not set the flag
- **Evidence:** Chunks of 250 sent one after another ([`src/modules/attendance/attendance.service.ts:306`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L306)); a failure after the first chunk leaves partial results; `attendanceMarked` is left to the app.
- **Impact:** Half-marked sessions; sessions shown as not marked although records exist.
- **Next:** Make re-runs idempotent (confirm with the attendance service) and set the flag after full success.

### TD-EVT-09 — Mark-attendance success envelope has swapped fields
- **Evidence:** `APIResponse.success(res, message)` called with two arguments ([`src/modules/attendance/attendance.service.ts:234`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L234)): `id` = results object, `result` = message, `responseCode` undefined.
- **Impact:** Clients reading `result` get a string; error-prone integrations.
- **Next:** Call `APIResponse.success(apiId, res, 'Created')`.

### TD-EVT-10 — Attendees module mostly stubbed
- **Evidence:** List by event and update always 404 (lookups commented out, [`src/modules/attendees/attendees.service.ts:119`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L119), [`src/modules/attendees/attendees.service.ts:295`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L295)); list by user queries a `"Users"` table not owned here ([`src/modules/attendees/attendees.service.ts:136`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.service.ts#L136)); create always registers the caller and allows duplicates; delete by user removes the user from all events without a message.
- **Impact:** Apps calling these get misleading results; data can be removed broadly.
- **Next:** Decide to remove or finish the module (Q-EVT-08).

### TD-EVT-11 — Front-door route list does not match the service
- **Evidence:** Front door allows `POST attendees/v1` (no handler) and not `PATCH attendees/v1`.
- **Impact:** Confusing 404s; dead configuration.
- **Next:** Align shiksha-middleware `apiConfig.ts` with the real routes.

### TD-EVT-12 — Multi-table writes without transactions; occurrence IDs change
- **Evidence:** Create writes three tables separately; clean-up only for recurring failures ([`src/modules/event/event.service.ts:1539`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1539)). Schedule changes delete and recreate `EventRepetition` rows ([`src/modules/event/event.service.ts:598`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L598)).
- **Impact:** Orphan rows after failures; attendance stored against old occurrence IDs no longer points to a date **[Inferred]**.
- **Next:** Wrap create/update in a transaction; keep occurrence IDs stable where possible or migrate references.

### TD-EVT-13 — Series edits only for weekly + end date
- **Evidence:** `Daily frequency is not implemented yet` ([`src/modules/event/event.service.ts:404`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L404)); end-by-occurrences not implemented ([`src/modules/event/event.service.ts:412`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L412)).
- **Impact:** Facilitators cannot change daily or count-based series; they must archive and recreate.
- **Next:** Product decision; implement or block such series at create time.

### TD-EVT-14 — Meeting passwords stored and returned by search
- **Evidence:** `meetingDetails.password` is accepted and stored in `EventDetails.meetingDetails` and every `EventRepetition.onlineDetails`; search selects all columns.
- **Impact:** Anyone who can search can read meeting passwords if apps send them.
- **Next:** Do not return passwords from list; confirm whether apps send them (Q-EVT-11).

### TD-EVT-15 — Search returns up to 1,000 wide rows; 404 when empty
- **Evidence:** Default `limit` 1000 with no cap; `er.*, e.*, ed.*` plus `COUNT(*) OVER()`; no declared indexes; empty → 404 ([`src/modules/event/event.service.ts:182`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L182)).
- **Impact:** Slow responses as data grows; apps must special-case 404.
- **Next:** Cap the limit, select needed columns, add indexes after `EXPLAIN`, return 200 with an empty list (coordinated with apps).

### TD-EVT-16 — Schema not managed in the repository
- **Evidence:** No migrations, no `synchronize`; entities declare NOT NULL on columns the code writes as null (`attendees`, `recordings`, `recurrenceEndDate`); the only index script sits unmerged on `performance` with wrong column names.
- **Impact:** New environments cannot be built from Git; drift between environments is invisible.
- **Next:** Dump the production schema as a baseline migration; adopt migrations (Q-EVT-03).

### TD-EVT-17 — Logs only in files inside the container
- **Evidence:** Winston file transports only; Zoom config printed at start-up; error logs include downstream response bodies.
- **Impact:** Logs lost on restart, invisible to `kubectl logs`/log shipping; possible personal data in logs.
- **Next:** Log JSON to stdout; redact downstream bodies.

### TD-EVT-18 — Missing settings fail late or with unclear errors
- **Evidence:** `TIMEZONE`, `EVENT_CREATION_LIMIT` checked per request; `.trim()` on undefined crashes start-up ([`src/modules/attendance/attendance.service.ts:47`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L47)); Zoom settings required even when attendance is unused.
- **Impact:** Confusing outages after configuration changes.
- **Next:** Validate configuration at start-up with a schema.

### TD-EVT-19 — Repeat-rule expansion depends on the server's time zone
- **Evidence:** `new Date(date.toLocaleString('en-US', {timeZone}))` ([`src/modules/event/event.service.ts:1630`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1630)) interprets the string in the process's local zone **[Inferred]**.
- **Impact:** Dates shift by the offset if the container is ever not UTC.
- **Next:** Use `moment.tz` (already a dependency) end to end; add tests with `TZ` set.

### TD-EVT-20 — Two production deploy paths; tag push deploys immediately
- **Evidence:** `prod-deployment.yaml` deploys on any `v*` tag to the default namespace; `qa-prod-deployment.yaml` deploys manually to `microservices`. Dev deploys from stale `dev-release-1.0.0`.
- **Impact:** Unreviewed production releases; two diverging production copies possible; dev not testing `main`.
- **Next:** Retire one workflow; add an approval gate; point dev at `main` (Q-EVT-05, Q-EVT-06).

### TD-EVT-21 — Container image built for development
- **Evidence:** `nest start` at runtime, `npm i`, extra `npm install pg --save`, no `.dockerignore`, root user; manifest has 1 replica, no probes, no resource limits.
- **Impact:** Slow and fragile starts, non-reproducible builds, larger attack surface, no self-healing on hangs.
- **Next:** Multi-stage build with `npm ci` and `node dist/main`, non-root user, probes and limits.

### TD-EVT-22 — Tests failing and not run in CI
- **Evidence:** 14 tests: 12 pass, 2 fail; `app.controller.spec.ts` does not compile; nothing tests recurrence generation, updates or attendance; no CI test step.
- **Impact:** Regressions in the most complex code go unnoticed.
- **Next:** Fix the three suites, add tests for `generateEventOccurrences` and attendance scoping, run tests in CI.

### TD-EVT-23 — Vulnerable and ageing dependencies
- **Evidence:** `npm audit --omit=dev`: 28 (4 critical, 15 high) including direct `axios`, `typeorm`, `@nestjs/*`; NestJS 10; `nest-winston` unused.
- **Impact:** Exposure to published advisories; harder upgrades later.
- **Next:** `npm audit fix` for non-breaking updates, then plan the NestJS 11 upgrade.

### TD-EVT-24 — Update copies any body field onto the entity
- **Evidence:** `Object.assign(existingEventDetails, updateBody, …)` (e.g. [`src/modules/event/event.service.ts:1206`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L1206)) with no `whitelist`.
- **Impact:** Callers can change fields the API does not intend (for example `createdBy`, `isRestricted`) **[Inferred]**.
- **Next:** Turn on `whitelist`/`forbidNonWhitelisted` and copy only allowed fields.

### TD-EVT-25 — No timeouts on outbound HTTP calls
- **Evidence:** `HttpModule` registered without options ([`src/modules/attendance/attendance.module.ts:12`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.module.ts#L12)); axios default is no timeout.
- **Impact:** A slow Zoom or user service holds requests open indefinitely.
- **Next:** Set timeouts per call; surface a clear error.

### TD-EVT-26 — Maintainability
- **Evidence:** ~1,860-line `event.service.ts`; empty `sentry.interceptor.ts`; unused `routeConfig.js`, `date.transformer.ts`, role-permission module; README is the NestJS starter; typos (`responseCode` ``OK` ``, `saveattendessRecord`).
- **Impact:** Slower onboarding; higher change risk.
- **Next:** Split the service (create / search / update / recurrence); delete dead code; write a real README.
