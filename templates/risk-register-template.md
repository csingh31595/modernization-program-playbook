# Risk Register Template

Written at the moment a risk or escalation is raised, per
`docs/04-risk-escalation.md` — not reconstructed afterward.

| Field | Example |
|---|---|
| Date raised | 2026-12-18 |
| Related job(s) | `release_expired_holds` |
| Raised by | (engineer name) |
| Category | Business decision needed (identity strategy / transaction behavior / testing scope / cross-team dependency / other) |
| Description | Oracle waits indefinitely on a locked stock row; should the Java equivalent wait, or fail after a bounded retry? |
| Escalated to | Tech lead |
| Escalated within | Same day (per escalation table in `docs/04-risk-escalation.md`) |
| Resolution | Bounded retry, 30-second limit, with `lock_version` field added to support write-before-read locking |
| Resolution date | 2026-12-20 |
| Follow-up needed? | Yes — document as a known behavioral difference in the job's tracker row |

## Open risks (living section, updated continuously)

| Date raised | Job | Category | Status | Owner |
|---|---|---|---|---|
| _(add rows as raised)_ | | | | |

## Resolved risks (append-only — do not delete rows, even old ones)

| Date raised | Job | Category | Resolution | Resolved date |
|---|---|---|---|---|
| _(move rows here once resolved)_ | | | | |
