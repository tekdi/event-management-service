# Authentication and authorization

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How callers are identified and what is (and is not) checked, end to end.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Summary

| Question | Answer |
|---|---|
| Does this service verify login tokens? | **No [Confirmed].** `@GetUserId()` decodes the token with `jwt-decode` and reads `sub`. It does not check the signature, issuer or expiry ([`src/common/decorators/userId.decorator.ts:14-26`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/decorators/userId.decorator.ts#L14-L26)) |
| Who verifies tokens? | shiksha-middleware (the front door), for the 7 routes it exposes (Keycloak RS256) **[Confirmed in shiksha-middleware]** |
| Are roles checked? | **No.** Not here (middleware commented out, [`src/app.module.ts:32`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/app.module.ts#L32)) and not at the front door on Pratham `main` (role checks removed there in 2025) |
| Is the program (tenant) checked? | Not for events. `tenantId` in the mark-attendance body is passed on to the user and attendance services |

## What the token is used for here

| Endpoint | Token use |
|---|---|
| Event create / list / update | `sub` becomes `createdBy` / `updatedBy`; list only logs it |
| Attendees create | `sub` becomes the attendee **and** `enrolledBy` — callers can only register themselves |
| Mark attendance | `sub` = who marked; the **raw `Authorization` header is forwarded** to the user and attendance services, which do their own checks ([`src/modules/attendance/attendance.service.ts:309`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/attendance/attendance.service.ts#L309)) |
| Attendees list / update / delete, role-permission | Token not read |

## Consequences

1. Through the front door, **any logged-in user** (learner included) can create, edit or archive any event, and trigger attendance marking for any date — the service cannot tell a facilitator from a learner (TD-EVT-02).
2. A caller **inside the cluster** who bypasses the front door can send any unsigned token and become any user ID; the role-permission and attendee endpoints need no token at all (TD-EVT-03).
3. Attendance marking is the one flow with a second line of defence: the user and attendance services receive the caller's real token **[Inferred]** — whether they enforce roles is documented in their own knowledge bases.

## The disabled in-service role check

`PermissionMiddleware` reads `user_roles[0]` from the token (again without verification), looks up `RolePermission(roleTitle, apiPath)` and allows the request if `requestType` contains the HTTP method ([`src/middleware/permission.middleware.ts:10`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/middleware/permission.middleware.ts#L10)). It is not applied. Whether this approach is abandoned is Q-EVT-02.

```mermaid
sequenceDiagram
  participant App
  participant GW as shiksha-middleware
  participant EMS as event-service
  App->>GW: POST /event-service/event/v1/create (Bearer token)
  GW->>GW: verify signature (Keycloak public key)
  GW->>EMS: forward with same Authorization header
  EMS->>EMS: jwt-decode token, read sub (no verification)
  EMS-->>App: 201 created (createdBy = sub)
```
