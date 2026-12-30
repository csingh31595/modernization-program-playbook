# Conversion Tracker Template

One row per legacy job. This is where a conversion's status lives, so nobody
has to piece it together from chat threads before a status meeting.

| Field | Example | Notes |
|---|---|---|
| Job name | `release_expired_holds` | Matches the legacy procedure/trigger name |
| Risk tier | High | Set at intake per `docs/02-sequencing-and-prioritization.md` |
| Business criticality | Revenue-critical | Set by product owner, not engineering |
| Testing tier | Tier 1: full comparison | Per `docs/03-review-standards.md` |
| Exposure | Money and inventory | Set at intake: money, inventory or external contract |
| Owner | (engineer name) | One named person, never "the team" |
| Reviewer (assigned in advance) | (reviewer name) | Named up front, see `docs/05-onboarding-new-engineers.md` |
| Status | In review | One of: Not started / In progress / In review / Blocked / Dev-and-testing-complete / Retired |
| `REQUIRES_DECISION` findings | `multi_table_transaction` (partly open: size limit, caller commit), `row_locking` (partly open: other writers and readers), `savepoint` (open: owner, date), `sequence_identity` (open: owner, date) | Every finding listed, with its resolution, or owner + date while still open. None open at dev-and-testing-complete |
| Known remaining differences from Oracle | `detail` field byte-length; sequence gap on retry | Per `docs/03-review-standards.md` point 5. List them all |
| Rollback procedure documented? | Not yet | Required before cutover, per `docs/07-incident-and-rollback-playbook.md` |
| Escalations raised | 1 (stock-lock retry behavior, open) | Cross-reference the risk register |
| Dependencies | None blocking | Tables/jobs this depends on or is depended on by |
| Cutover group | Holds and refunds | Jobs and applications that switch together, per `docs/08-cutover.md` |
| Cutover sign-off | (tech lead, product owner, date) | Recorded before the switch. Blank until then |
| Cutover date | | Start of the bake period |
| Date entered queue | 2026-12-01 | |
| Date dev-and-testing-complete | | Blank until all four points are met |

## Status definitions

- **Not started:** queued, not assigned.
- **In progress:** assigned, being translated and tested.
- **In review:** there's a PR, a reviewer, and the checklist is being worked
  through.
- **Blocked:** waiting on a decision or dependency. It needs a risk register
  entry that says why.
- **Dev-and-testing-complete:** all four points in
  `docs/01-program-overview.md` are met. No partial credit.
- **Retired:** decommissioned without converting, see
  `docs/02-sequencing-and-prioritization.md`.

## Applications in a cutover group

One row per application that reads or writes the group's data.

| Application | Owner | Cutover group | Changes needed | Ready? |
|---|---|---|---|---|
| _(add rows at intake)_ | | | | |
