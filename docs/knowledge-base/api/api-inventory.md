# API inventory — event-management-service

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Index of every HTTP endpoint, extracted from controller decorators, with whether the shiksha-middleware front door exposes it.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

**Totals [Confirmed]:** 13 endpoints in 5 controllers. **None** verifies a login token or checks a role. 5 decode the token (without verifying it) to read the caller's user ID. **7** are on shiksha-middleware's approved list (`main` @ `1661352`, checked 2026-12-04); the rest are reachable only from inside the network.

Global prefix `/event-service` ([`src/main.ts:8`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L8)); Swagger UI at `/api/swagger-docs` ([`src/main.ts:20`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L20)), which is **outside** the prefix; port 3000 ([`src/main.ts:22`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L22)).

Columns: **UID** = reads the user ID from the token · **FD** = exposed through the front door · **VP** = route has a `ValidationPipe` · **DTO** = body has a DTO class (✗ = typed `string`, no validation).

**Front-door mismatches [Confirmed]:** the front door allows `POST /event-service/attendees/v1` (no such handler, so 404) and does **not** allow `PATCH /event-service/attendees/v1` (the update endpoint, which is stubbed anyway). The 4 `role-permission` endpoints are internal only.


### app

Reference: [reference/event-management-service/app.md](reference/event-management-service/app.md)

| Method | Path | UID | FD | VP | DTO | Source |
|---|---|---|---|---|---|---|
| GET | `/event-service` |  |  |  | — | [`src/app.controller.ts:8`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/app.controller.ts#L8) |

### attendance

Reference: [reference/event-management-service/attendance.md](reference/event-management-service/attendance.md)

| Method | Path | UID | FD | VP | DTO | Source |
|---|---|---|---|---|---|---|
| POST | `/event-service/attendance/v1/markeventattendance` | ✓ | ✓ | ✓ | ✓ | [`src/modules/attendance/attendance.controller.ts:26`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.controller.ts#L26) |

### attendees

Reference: [reference/event-management-service/attendees.md](reference/event-management-service/attendees.md)

| Method | Path | UID | FD | VP | DTO | Source |
|---|---|---|---|---|---|---|
| POST | `/event-service/attendees/v1/create` | ✓ | ✓ | ✓ | ✓ | [`src/modules/attendees/attendees.controller.ts:33`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L33) |
| POST | `/event-service/attendees/v1/list` |  | ✓ | ✓ | ✓ | [`src/modules/attendees/attendees.controller.ts:53`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L53) |
| PATCH | `/event-service/attendees/v1` |  |  | ✓ | ✓ | [`src/modules/attendees/attendees.controller.ts:71`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L71) |
| DELETE | `/event-service/attendees/v1` |  | ✓ | ✓ | ✓ | [`src/modules/attendees/attendees.controller.ts:83`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendees/attendees.controller.ts#L83) |

### event

Reference: [reference/event-management-service/event.md](reference/event-management-service/event.md)

| Method | Path | UID | FD | VP | DTO | Source |
|---|---|---|---|---|---|---|
| POST | `/event-service/event/v1/create` | ✓ | ✓ | ✓ | ✓ | [`src/modules/event/event.controller.ts:58`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L58) |
| POST | `/event-service/event/v1/list` | ✓ | ✓ | ✓ | ✓ | [`src/modules/event/event.controller.ts:87`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L87) |
| PATCH | `/event-service/event/v1/:id` | ✓ | ✓ | ✓ | ✓ | [`src/modules/event/event.controller.ts:110`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.controller.ts#L110) |

### role-permission

Reference: [reference/event-management-service/role-permission.md](reference/event-management-service/role-permission.md)

| Method | Path | UID | FD | VP | DTO | Source |
|---|---|---|---|---|---|---|
| POST | `/event-service/role-permission/create` |  |  |  | ✓ | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:12`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L12) |
| POST | `/event-service/role-permission/get` |  |  |  | **✗** | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:24`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L24) |
| POST | `/event-service/role-permission/update` |  |  |  | ✓ | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:37`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L37) |
| DELETE | `/event-service/role-permission/delete` |  |  |  | **✗** | [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:48`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L48) |
