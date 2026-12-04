# Initial code review

> **Repository:** `tekdi/event-management-service` · **Branch:** `main` · **Commit:** `8cac78c` · **Documented:** 2026-12-04
>
> **Purpose:** Overall first-pass assessment of code quality, strengths and priorities.
>
> **Evidence labels:** **[Confirmed]** confirmed in code · **[Inferred]** inferred from code (evidence given) · **[Needs confirmation]** must be validated by the project team

## Strengths

- Clear three-layer model (details / series / dated occurrence) that supports editing a single date.
- Careful, well-commented recent work: multi-cohort support (dual-key reads, merge of metadata, entity hook), and attendance hardening (paging rosters, limited parallelism, retries, chunking, empty-meeting handling) — the comments explain production incidents that shaped the code.
- Strict date validation on create (UTC `Z`, end-time consistency for repeat rules).
- Adapter pattern ready for more meeting providers.
- The repository's own `docs/` notes are accurate and useful.

## Main concerns (see the register)

1. **Security:** SQL built from strings in search (TD-EVT-01); no role checks and unverified tokens (TD-EVT-02/03).
2. **Integration contracts:** Kafka message types and delete payload do not match reports (TD-EVT-04); silent publish failures (TD-EVT-06).
3. **Data integrity:** no transactions; occurrence IDs replaced on schedule changes (TD-EVT-12); mass assignment on update (TD-EVT-24).
4. **Delivery:** tag push deploys production; dev on a stale branch (TD-EVT-20); dev-mode container (TD-EVT-21).
5. **Quality:** core logic untested, failing suites, no CI tests (TD-EVT-22).

## Code shape

| Metric | Value |
|---|---|
| `event.service.ts` | ~1,860 lines, ~40 methods |
| Response styles | Envelope via `APIResponse` (manual `@Res()` everywhere) |
| Validation | Route-level only, no `whitelist` |
| Dead code | attendees stubs, role-permission module, permission middleware, transformer, empty interceptor, `routeConfig.js` |

## Suggested order of work

1. Parameterise the search query and cap `limit` (small, high value).
2. Decide roles and enforce them (with the front-door team).
3. Fix Kafka message types/payloads with the reports team.
4. Retire one production workflow; point dev at `main`; add tests to CI.
5. Baseline the schema as migrations.
