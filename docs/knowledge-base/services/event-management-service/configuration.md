# Configuration

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Every setting the service reads, its purpose, default and where it is used.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

Extracted by searching `src/` for `process.env.*` and `configService.get(...)` **[Confirmed]**. There is no `.env.example` and no validation schema. In Kubernetes all values come from the secret `event-service-config` (`manifest/event-service.yaml`); the deploy workflows write it from a GitHub secret.

## Core

| Variable | Purpose | Default | Required / checked when | Used in |
|---|---|---|---|---|
| `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_DATABASE`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD` | Database (password is secret) | — | startup | `src/common/database-modules.ts` |
| `TIMEZONE` | IANA zone used to expand repeat rules (e.g. `Asia/Kolkata`) **[Inferred value]** | — | every create/list/update request | [`src/modules/event/event.service.ts:70`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L70) |
| `EVENT_CREATION_LIMIT` | Max dates one repeating event may generate; must be > 0 | — | recurring create **and every update** | [`src/modules/event/event.service.ts:67`](https://github.com/tekdi/event-management-service/blob/8cac78c/src/modules/event/event.service.ts#L67) |

## Attendance

| Variable | Purpose | Required |
|---|---|---|
| `USER_SERVICE` | Base URL of user-microservice | startup |
| `ATTENDANCE_SERVICE` | Base URL of attendance-microservice | startup |
| `ONLINE_MEETING_ADAPTER` | Adapter name; only `zoom` exists. Also compared with each event's provider | startup |
| `ZOOM_ACCOUNT_ID` | Zoom account | startup |
| `ZOOM_USERNAME`, `ZOOM_PASSWORD` | Zoom app credentials (**secret**) | startup |
| `ZOOM_AUTH_URL` | Zoom OAuth token URL | startup |
| `ZOOM_PAST_MEETINGS` | Zoom "past meetings" API base URL | startup |

## Kafka

| Variable | Purpose | Default |
|---|---|---|
| `KAFKA_ENABLED` | `true` turns publishing on | off |
| `KAFKA_BROKERS` | Comma-separated brokers | `localhost:9092` |
| `KAFKA_HOST` | Read into config, not used | `localhost:9092` |
| `KAFKA_CLIENT_ID` | Client ID | **`tracking-service`** (copy-paste; set it explicitly) |
| `KAFKA_TOPIC` | Topic for all messages; shiksha-reports listens on `event-topic` | `event-topic` |
| `KAFKA_TOPIC_PARTITIONS` | Used only if the service creates the topic | 3 |
| `KAFKA_TOPIC_REPLICATION_FACTOR` | same | 1 |
| `KAFKA_TOPIC_RETENTION_MS` | same | 604800000 (7 days) |

## Read but unused

`TIMEZONE_OFFSET`, `TIMEZONE_OFFSET_STRING` — only in `date.transformer.ts`, which nothing imports **[Confirmed]**.

## Per-environment values

Not in Git. Values for dev, QA and production (especially `TIMEZONE`, `EVENT_CREATION_LIMIT`, `KAFKA_TOPIC`, `KAFKA_ENABLED`) are Q-EVT-10 and Q-EVT-04.
