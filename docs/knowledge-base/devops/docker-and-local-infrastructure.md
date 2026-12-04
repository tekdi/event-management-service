# Docker and local infrastructure

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How the container image is built and what is needed around it.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Dockerfile **[Confirmed]**

```dockerfile
FROM node:22.23.4-alpine as dependencies
WORKDIR /app
COPY . ./
RUN npm i
RUN npm install pg --save
EXPOSE 3000
CMD ["npm", "start"]
```

| Observation | Effect |
|---|---|
| `CMD npm start` = `nest start` | Compiles TypeScript **every time the container starts** and keeps dev tooling in the image; `start:prod` (`node dist/main`) exists but is not used |
| `npm i` instead of `npm ci`; then `npm install pg --save` | Lock file can drift at build time; builds are not reproducible |
| `COPY . ./` with no `.dockerignore` | Copies `.git`, local `node_modules` and any local `.env` into the image |
| Single stage, runs as `root` | Larger image, no least-privilege |
| No `HEALTHCHECK` | Kubernetes has no probes either |

The dev server uses a different Dockerfile, written from the `DOCKERFILE_CONTENT` secret by `main.yml` **[Confirmed]**; its content is not in Git.

## Local infrastructure

There is no `docker-compose.yml`. To run locally you need PostgreSQL with the schema already created, and optionally Kafka. A minimal local stack (Postgres + optional Kafka) would help new developers; see [setup](../services/event-management-service/setup.md).
