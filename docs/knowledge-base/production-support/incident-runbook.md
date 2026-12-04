# Incident runbook

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** First-response steps for an event-management-service incident. Contacts and dashboards are not in the repository.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## 1. Assess

| Check | Command / place |
|---|---|
| Pod running? | `kubectl get pods -n <ns> -l app=eventmanagement` |
| Recent deploy? | GitHub Actions runs; latest `v*` tag (a tag deploys prod automatically) |
| Start-up errors | `kubectl logs deploy/eventmanagement -n <ns>` (start-up and Kafka only) |
| Business errors | `kubectl exec … -- tail -n 500 error.log` |
| Dependencies | PostgreSQL reachable; user, attendance services healthy; Zoom status |

## 2. Common incidents

| Incident | Immediate action |
|---|---|
| Crash loop after deploy | Roll back with `qa-prod-deployment.yaml` and the previous tag; check for a missing setting (`trim` error) |
| All list calls fail | Database down, or `TIMEZONE` missing (400 on every call) |
| Attendance marking 500s | user or attendance service failing; these calls have no timeout, so requests can hang until the front door gives up |
| Suspected misuse (events edited by learners, odd search strings) | Preserve `combined.log`/`error.log` **before** restarting (they are lost on restart); involve the security owner; see TD-EVT-01/02 |
| Reports out of sync | Check Kafka; the service does not retry failed publishes |

## 3. After the incident

Record the timeline, the tag deployed, and any manual data change. Missing for a complete runbook (Q-EVT-14): on-call contacts, dashboards, log shipping, database backup and restore procedure, and the owning team for Zoom credentials.
