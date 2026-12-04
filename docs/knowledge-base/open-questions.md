# Open questions for the project team

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Everything this review could not answer from the event-management-service code, with the documents each answer affects.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

| # | Question | Why it matters | Affects |
|---|---|---|---|
| Q-EVT-01 | Who triggers attendance marking — a facilitator button in the app, or `pratham-microservice` cron jobs (00:00 / 01:00 per this repo's docs)? Where is the `pratham-microservice` repository, and which event routes does it call (directly or via pratham-middleware)? | Decides real callers, load and whether past dates are processed automatically | [online-meeting-attendance](business-logic/online-meeting-attendance.md), [service-dependency-map](architecture/service-dependency-map.md) |
| Q-EVT-02 | Which roles may create, edit, archive events and mark attendance? Is the in-service `RolePermission` approach abandoned? | Today any logged-in user can do all of it | [authentication-authorization](architecture/authentication-authorization.md), TD-EVT-02 |
| Q-EVT-03 | Can we have a schema dump per environment? Do the foreign keys, NOT NULL rules and indexes match the entities? Was the cohort backfill run, the GIN index created, and anything from the `performance` branch script applied? | Schema is not in Git; entities conflict with code | [indexes-and-constraints](database/indexes-and-constraints.md), [migrations](database/migrations.md), TD-EVT-16 |
| Q-EVT-04 | What are `KAFKA_ENABLED`, `KAFKA_TOPIC` and `KAFKA_CLIENT_ID` in each environment? Are reports logging validation failures for attendee messages? | Reports sync depends on it | [integration-overview](architecture/integration-overview.md), TD-EVT-04/05 |
| Q-EVT-05 | Is `prod-deployment.yaml` still active (a `v*` tag deploys to the default namespace)? Which namespace is production — default or `microservices`? | Possible unreviewed or duplicate production deployments | [build-and-deployment](devops/build-and-deployment.md), TD-EVT-20 |
| Q-EVT-06 | Why does dev deploy from `dev-release-1.0.0` (30 commits behind `main`)? What does the dev server's `deploy.sh` and secret Dockerfile do? | Dev may not run what is merged | [build-and-deployment](devops/build-and-deployment.md) |
| Q-EVT-07 | What is the rule for "present": a minimum number of minutes (is that `idealTime`)? How should re-joins be counted? Should facilitators be marked? | Attendance accuracy | [online-meeting-attendance](business-logic/online-meeting-attendance.md), TD-EVT-07 |
| Q-EVT-08 | Does any app still call the attendee endpoints (list, delete, create)? Can the module be removed? | Mostly stubbed; delete-by-user is broad | [event-attendees](business-logic/event-attendees.md), TD-EVT-10 |
| Q-EVT-09 | Is Google Meet attendance needed? What is `ONLINE_MEETING_ADAPTER` in each environment? | Meet sessions cannot be marked | [integration-overview](architecture/integration-overview.md) |
| Q-EVT-10 | What are `TIMEZONE` and `EVENT_CREATION_LIMIT` per environment? Do containers run in UTC? | Time correctness and series size | [configuration](services/event-management-service/configuration.md), TD-EVT-19 |
| Q-EVT-11 | Do apps send meeting passwords in `meetingDetails`? Should search hide them? | Privacy | TD-EVT-14 |
| Q-EVT-12 | What do the `aspire-leaders` branches and `al-v*` tags deploy, and do they share a database or Kafka topic with Pratham? | Scope of this documentation | [repository-inventory](architecture/repository-inventory.md) |
| Q-EVT-13 | Will the attendance service keep `api/v1/attendance/bulkAttendance`? Is re-sending the same records an overwrite or a duplicate there? | Attendance re-runs and future upgrades | [integration-overview](architecture/integration-overview.md), TD-EVT-08 |
| Q-EVT-14 | On-call contacts, dashboards, log shipping, database backup and restore, owner of the Zoom app credentials | Runbook completeness | [incident-runbook](production-support/incident-runbook.md) |
| Q-EVT-15 | When a series schedule changes and dates are regenerated with new IDs, what should happen to attendance already saved against the old IDs? | Possible orphaned attendance | [event-updates](business-logic/event-updates.md), TD-EVT-12 |
