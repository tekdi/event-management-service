# Dependency inventory

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Runtime dependencies with installed versions and known advisories.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Versions from `package-lock.json` at the documented commit **[Confirmed]**. Advisories from `npm audit --package-lock-only --omit=dev` run on 2026-12-04 (results change as advisories are published).

| Package | Installed | Used for | Note |
|---|---|---|---|
| `@nestjs/core`, `common`, `platform-express` | 10.4.4 | Framework | High advisories via Express stack; NestJS 11 is current |
| `@nestjs/config` | 3.2.3 | Settings | High advisory (direct) |
| `@nestjs/swagger` | 7.4.2 | API docs | High advisory (direct) |
| `@nestjs/typeorm` / `typeorm` | 10.0.2 / 0.3.20 | Database | High advisory on `typeorm` (direct) |
| `pg` | 8.13.0 | PostgreSQL driver | Dockerfile also runs `npm install pg --save` |
| `@nestjs/axios` / `axios` | 3.1.3 / 1.7.9 | Zoom, user, attendance calls | High advisory on `axios` (direct) |
| `kafkajs` | 2.2.4 | Producer | — |
| `class-validator` / `class-transformer` | 0.14.1 / 0.5.1 | Validation | `validator` advisory (high) |
| `jwt-decode` | 4.0.0 | Read `sub` from token | Decodes only, never verifies |
| `moment-timezone` | 0.5.45 | Time-zone conversion | Moment is in maintenance mode |
| `winston` | 3.16.0 | Logging | — |
| `nest-winston` | 1.9.7 | — | **Not imported** |
| `rxjs`, `reflect-metadata` | 7.8.1, 0.1.x | Nest runtime | — |

## Audit totals (production dependencies)

| Critical | High | Moderate | Low | Total |
|---|---|---|---|---|
| 4 | 15 | 7 | 2 | 28 |

Critical (all transitive): `cross-spawn`, `form-data`, `proxy-addr`, `sha.js`. `npm audit fix` resolves part without breaking changes; the rest needs the NestJS 11 / `@nestjs/typeorm` 11+ upgrade. Do not run `--force` without testing.
