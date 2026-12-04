# API reference — attendance

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Endpoint reference for the `attendance` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are documented only as far as the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /event-service/attendance/v1/markeventattendance`

- **Handler:** `EventAttendance.markEventAttendance()` — [`src/modules/attendance/attendance.controller.ts:26`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.controller.ts#L26)
- **Login check in this service:** `@GetUserId()` requires an `Authorization: Bearer …` header and **decodes** it to read `sub` (the user ID). The signature is **not verified** (`jwt-decode`), so this is identification, not authentication **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `attendanceService.markAttendanceForMeetingParticipants()`
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`MarkMeetingAttendanceDto`** — [`src/modules/attendance/dto/markAttendance.dto.ts:4`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/dto/markAttendance.dto.ts#L4)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `markAttendanceBy` | `string` | Yes | `IsEnum(['email', 'username'], { message: 'Attendance can marked on basis of e)`, `IsNotEmpty` |
| `meetingId` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `eventRepetitionId` | `string` | Yes | `IsUUID`, `IsNotEmpty` |
| `attendanceDate` | `string` | Yes | `IsNotEmpty`, `Matches(/^\d{4}-\d{2}-\d{2}$/, { message: 'Please provide a valid date in the )` |
| `scope` | `string` | Yes | `IsString`, `IsNotEmpty` |
| `tenantId` | `string` | Yes | `IsUUID`, `IsNotEmpty` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

