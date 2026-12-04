# Local development

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Day-to-day workflow for changing event-management-service safely.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Scripts (`package.json`)

| Command | Does |
|---|---|
| `npm run start:dev` | Watch mode |
| `npm run build` | Compile to `dist/` |
| `npm run start:prod` | `node dist/main` |
| `npm test` | Jest unit tests (`src/**/*.spec.ts`) |
| `npm run test:e2e` | Default e2e skeleton |
| `npm run lint` / `format` | ESLint with `--fix` / Prettier |

## Working with the code

- Almost all event logic is in `src/modules/event/event.service.ts`. Read [event-updates](../business-logic/event-updates.md) before touching the update tree; small changes there affect regenerated occurrence IDs.
- Dates: always UTC strings ending in `Z` in requests; the server expands repeat rules in `TIMEZONE`. Run the service with the container/host in UTC.
- Validation is per-route. If you add an endpoint, add `ValidationPipe` yourself (there is no global one) and consider `whitelist: true`.
- Search SQL is built as a string. Any new filter must use parameters, not `'${value}'` (TD-EVT-01).
- Kafka is optional locally: leave `KAFKA_ENABLED` unset.
- Attendance marking needs Zoom credentials and reachable user/attendance services; test it only against a dev setup, never production.

## Tests today

`npm test` runs 5 suites / 14 tests: 12 pass, 2 fail, and one suite does not compile (`app.controller.spec.ts` calls a method that no longer exists). See [test-coverage-and-gaps](../technical-debt/test-coverage-and-gaps.md).

## Git workflow

Fork, add `upstream`, branch from `main`, open a PR to `tekdi/event-management-service:main`. Note that dev deploys from `dev-release-1.0.0`, so merged work does not reach dev until that branch is updated (Q-EVT-06).
