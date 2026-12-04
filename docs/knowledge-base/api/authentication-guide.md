# API authentication guide

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** What a client must send to call event-management-service, directly or through the front door.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Through shiksha-middleware (normal path)

1. Get a Keycloak access token for the user (the user service's login endpoint returns it).
2. Call the front door with the same path the service uses, e.g. `POST {{gateway}}/event-service/event/v1/list`, with `Authorization: Bearer <token>`.
3. The front door verifies the signature and forwards the header unchanged. Only the 7 routes in [api-inventory](api-inventory.md) are allowed.

## What the service itself needs

| Endpoint group | Header | What happens without it |
|---|---|---|
| Event create / list / update, attendees create, mark attendance | `Authorization: Bearer <JWT>` with a `sub` claim | 401 `Invalid or missing token` / `Auth token invalid` / `Token missing user identifier (sub)` ([`src/common/decorators/userId.decorator.ts:14`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/common/decorators/userId.decorator.ts#L14)) |
| Attendees list / update / delete, role-permission, `GET /` | none | — |
| Mark attendance | also `tenantId` **in the body** | 400 validation error |

The service **does not verify** the token (signature, expiry, issuer); it only decodes it. Do not expose port 3000 outside the cluster (TD-EVT-03).

## Swagger

Swagger UI is served at `/api/swagger-docs` (outside the `event-service` prefix) and declares an `access-token` API-key header named `Authorization` ([`src/main.ts:13`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/main.ts#L13)). Paste `Bearer <token>` there. Whether Swagger is reachable in shared environments is not visible from the repository **[Needs confirmation]**.

## Local testing

Because the token is only decoded, any well-formed JWT with a `sub` works against a local instance. Use a token from a dev Keycloak or a locally generated test token; never paste production tokens into Postman collections or commit them.
