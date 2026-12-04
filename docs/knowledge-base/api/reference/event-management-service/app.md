# API reference — app

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Endpoint reference for the `app` module, generated from controller and DTO source with the TypeScript compiler API. Response payloads are documented only as far as the code shows; see [error-handling.md](../../error-handling.md).
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## `GET /event-service`

- **Handler:** `AppController.getWelcome()` — [`src/app.controller.ts:8`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/app.controller.ts#L8)
- **Login check in this service:** none — no token is read **[Confirmed]**
- **Role check:** none in this service (the permission middleware is commented out in `src/app.module.ts`) **[Confirmed]**
- **Reachable through shiksha-middleware (`main`):** **no** — not on the front door's approved list; only callers inside the network can reach it **[Confirmed]**
- **Request validation:** **none** — no `ValidationPipe` on this route and none globally **[Confirmed]**
- **Delegates to:** `appService.getWelcomeMessage()`
- **Response body:** standard envelope (`id, ver, ts, params, responseCode, result`); the `result` shape needs verification against a running environment.

