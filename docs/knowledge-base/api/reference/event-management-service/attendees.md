# API reference — attendees

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Endpoint reference for the `attendees` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are documented only as far as the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /event-service/attendees/v1/create`

- **Handler:** `AttendeesController.create()` — [`src/modules/attendees/attendees.controller.ts:33`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L33)
- **Login check in this service:** `@GetUserId()` requires an `Authorization: Bearer …` header and **decodes** it to read `sub` (the user ID). The signature is **not verified** (`jwt-decode`), so this is identification, not authentication **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `attendeesService.createAttendees()`
- **Note:** Always registers the **caller** (user ID from the token), not a list of users. The duplicate check is disabled, so repeated calls create duplicate rows [Confirmed].
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`EventAttendeesDTO`** — [`src/modules/attendees/dto/EventAttendance.dto.ts:5`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/dto/EventAttendance.dto.ts#L5)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `eventAttendeesId` | `string` | No | _none_ |
| `eventId` | `string` | Yes | `IsUUID` |
| `status` | `string` | Yes | `IsEnum(['published', 'unpublished'], { message: 'Status must be one of: publi)`, `IsNotEmpty`, `IsString` |
| `enrolledBy` | `string` | No | `IsUUID` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

## `POST /event-service/attendees/v1/list`

- **Handler:** `AttendeesController.searchAttendees()` — [`src/modules/attendees/attendees.controller.ts:53`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L53)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `attendeesService.getAttendees()`
- **Note:** **Partly stubbed [Confirmed]:** with `eventId` (alone or with `userId`) the database lookup is commented out, so the answer is always 404. With `userId` alone it reads a `"Users"` table that this service does not define — see [attendees business logic](../../../business-logic/event-attendees.md).
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`SearchAttendeesDto`** — [`src/modules/attendees/dto/searchAttendees.dto.ts:5`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/dto/searchAttendees.dto.ts#L5)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | No | `IsUUID` |
| `eventId` | `string` | No | `IsUUID` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

## `PATCH /event-service/attendees/v1`

- **Handler:** `AttendeesController.update()` — [`src/modules/attendees/attendees.controller.ts:71`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L71)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `attendeesService.updateAttendees()`
- **Note:** **Stubbed [Confirmed]:** the record lookup is commented out (`attendees = null`), so every call returns 404. Also **not** on the front door's list.
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`UpdateAttendeesDto`** — [`src/modules/attendees/dto/updateAttendees.dto.ts:5`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/dto/updateAttendees.dto.ts#L5)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | Yes | `IsUUID` |
| `eventId` | `string` | Yes | `IsUUID` |
| `status` | `string` | No | `IsEnum(['published', 'unpublished'], { message: 'Status must be one of: publi)`, `IsString`, `IsNotEmpty` |
| `isAttended` | `boolean` | No | `IsBoolean` |
| `duration` | `number` | No | `IsNumber` |
| `joinedLeftHistory` | `any` | No | `IsObject`, `IsNotEmptyObject` |
| `updatedAt` | `Date` | No | _none_ |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

## `DELETE /event-service/attendees/v1`

- **Handler:** `AttendeesController.remove()` — [`src/modules/attendees/attendees.controller.ts:83`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L83)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** yes — the front door verifies the login token before forwarding **[Confirmed]**
- **Request validation:** a route-level `ValidationPipe({ transform: true })` **[Confirmed]**
- **Delegates to:** `attendeesService.deleteAttendees()`
- **Note:** Send **either** `eventId` **or** `userId`. Both together → 501 Not Implemented. `userId` alone removes that person from **every** event.
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`SearchAttendeesDto`** — [`src/modules/attendees/dto/searchAttendees.dto.ts:5`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/dto/searchAttendees.dto.ts#L5)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `userId` | `string` | No | `IsUUID` |
| `eventId` | `string` | No | `IsUUID` |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

