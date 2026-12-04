# API reference — role-permission

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Endpoint reference for the `role-permission` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are documented only as far as the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `POST /event-service/role-permission/create`

- **Handler:** `RolePermissionMappingController.createPermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:12`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L12)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Request validation:** **none** — no `ValidationPipe` on this route and none globally **[Confirmed]**
- **Delegates to:** `rolePermissionService.createPermission()`
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`RolePermissionCreateDto`** — [`src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts:1`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts#L1)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `roleTitle` | `string` | Not validated | _none_ |
| `permissionId` | `string` | No | _none_ |
| `apiPath` | `string` | Not validated | _none_ |
| `requestType` | `string` | Not validated | _none_ |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

## `POST /event-service/role-permission/get`

- **Handler:** `RolePermissionMappingController.getPermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:24`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L24)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Request validation:** **none** — no `ValidationPipe` on this route and none globally **[Confirmed]**
- **Delegates to:** `rolePermissionService.getPermission()`
- **Note:** 2 `@Body()` parameters, each typed `string` but each receiving the **whole** body object **[Confirmed]**.
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

Typed `string` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

## `POST /event-service/role-permission/update`

- **Handler:** `RolePermissionMappingController.updatePermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:37`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L37)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Request validation:** **none** — no `ValidationPipe` on this route and none globally **[Confirmed]**
- **Delegates to:** `rolePermissionService.updatePermission()`
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

**`RolePermissionCreateDto`** — [`src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts:1`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/dto/role-permission-create-dto.ts#L1)

| Field | Type | Required* | Validation decorators |
|---|---|---|---|
| `roleTitle` | `string` | Not validated | _none_ |
| `permissionId` | `string` | No | _none_ |
| `apiPath` | `string` | Not validated | _none_ |
| `requestType` | `string` | Not validated | _none_ |

\* **Yes** = a validator rejects a missing value · **Conditional** = checked only when the `ValidateIf` condition holds · **No** = optional · **Not validated** = no decorators, accepted as sent. There is **no global `ValidationPipe`** (`src/main.ts`); validation runs only where a route declares one, and none of them sets `whitelist`, so undeclared properties pass through.

## `DELETE /event-service/role-permission/delete`

- **Handler:** `RolePermissionMappingController.deletePermission()` — [`src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts:48`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/permissionRbac/rolePermissionMapping/role-permission-mapping.controller.ts#L48)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Request validation:** **none** — no `ValidationPipe` on this route and none globally **[Confirmed]**
- **Delegates to:** `rolePermissionService.deletePermission()`
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

**Request body**

Typed `string` — no DTO class, so **no validation rules apply** to this body **[Confirmed]**.

