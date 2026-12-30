# Risk Register Template

Fill this in when the risk is raised, not afterwards
(`docs/04-risk-escalation.md`).

| Field | Example |
|---|---|
| Date raised | 2026-12-18 |
| Related job(s) | `release_expired_holds` |
| Raised by | (engineer name) |
| Category | Business decision needed (identity strategy / transaction behavior / testing scope / cross-team dependency / other) |
| Description | Oracle waits indefinitely on a locked stock row; should the Java equivalent wait, or fail after a bounded retry? |
| Escalated to | Product owner for that domain |
| Escalated within | 1 business day (per escalation table in `docs/04-risk-escalation.md`) |
| Resolution | Open. Mitigation in place: bounded retry, 30-second limit, with a `lock_version` field |
| Resolution date | |
| Follow-up needed? | Yes, document as a known behavioral difference in the job's tracker row |

## Open risks

| Date raised | Job | Category | Status | Owner |
|---|---|---|---|---|
| _(add rows as raised)_ | | | | |

## Resolved risks (only add rows, never delete them)

| Date raised | Job | Category | Resolution | Resolved date |
|---|---|---|---|---|
| _(move rows here once resolved)_ | | | | |

## Dependency mapping

Kept per cutover group, per
`docs/02-sequencing-and-prioritization.md`.

| Cutover group | Shared tables | Upstream / downstream jobs | Database behavior (triggers, constraints, cascades, defaults) and decision | Agreed data model |
|---|---|---|---|---|
| _(add rows at intake)_ | | | | |
