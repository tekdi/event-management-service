# Build and deployment

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** How event-management-service is built and deployed to each environment, from the GitHub Actions workflows.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Workflows **[Confirmed]** (`.github/workflows/`)

| File | Trigger | What it does | Target |
|---|---|---|---|
| `main.yml` | push to **`dev-release-1.0.0`** | SSH to the dev server, write `Dockerfile` and `.env` from secrets, run `./deploy.sh` | Dev server (not Kubernetes) |
| `build.yaml` | push of a tag `v*`, or manual | Build image, push to ECR as `<repo>:<tag>` | ECR (GitHub environment `qa` by default) |
| `prod-deployment.yaml` | push of a tag **`v*`** | Build and push the image **again**, write `manifest/configmap.yaml` from `ENV_FILE_CONTENT_PROD`, `kubectl apply` the manifest and configmap **in the default namespace** of the prod EKS cluster | **Production**, automatically |
| `qa-prod-deployment.yaml` | manual (`environment` = qa/prod, `tag`) | Write configmap from `ENV_FILE_CONTENT` (base64), apply manifest, `rollout restart` in namespace `microservices` (prod) or `microservices-qa` | QA or production |

```mermaid
flowchart LR
  D[push dev-release-1.0.0] --> DEV[Dev server via SSH + deploy.sh]
  T[push tag v*] --> B[build.yaml → ECR]
  T --> P[prod-deployment.yaml → build + kubectl apply, default namespace]
  M[manual run] --> Q[qa-prod-deployment.yaml → namespace microservices / microservices-qa]
```

## Things to know

1. **A `v*` tag deploys to production immediately** through `prod-deployment.yaml`, with no approval step, while the newer manual workflow deploys to a **different namespace** (`microservices`). Which one is the real production path, and whether the older workflow is disabled in GitHub settings, is Q-EVT-05 (TD-EVT-20). The `al-v*` tags of the Aspire Leaders line do not match `v*`.
2. **Dev runs `dev-release-1.0.0`**, last updated 2025-06-23 and 30 commits behind `main` — the multi-cohort and attendance fixes are not on that branch (Q-EVT-06).
3. Neither workflow runs `npm test` or lint. A broken build is only caught by `docker build`.
4. `prod-deployment.yaml` prints the rendered manifest to the log (`cat`). The manifest holds no secrets (values come from the secret `event-service-config`), but the configmap file written from `ENV_FILE_CONTENT_PROD` is applied with `kubectl apply`; check it is a `Secret` named `event-service-config`, as the manifest expects **[Needs confirmation]**.
5. Deploy order relative to other services: none required by code; the repository's multi-cohort note recommends deploying close to `pratham-microservice`.

## Kubernetes manifest (`manifest/event-service.yaml`)

| Setting | Value |
|---|---|
| Deployment / Service | `eventmanagement`, ClusterIP port 3000 |
| Replicas | 1 |
| Image pull | `Always`, image `${ECR_REPOSITORY}:${IMAGE_TAG}` |
| Config | `envFrom.secretRef: event-service-config` |
| Probes | **none** (no liveness/readiness) |
| Resources | `{}` (no requests/limits) |

## Rollback

Re-run `qa-prod-deployment.yaml` with the previous tag (images are kept in ECR by tag). For the tag-triggered path, push nothing; use the manual workflow. Verify with `kubectl rollout status deployment eventmanagement -n <namespace>`.
