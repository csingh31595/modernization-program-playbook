# Conversion Tracker Template

One row per legacy job entering the program. This is the single source
of truth for a conversion's status — not a proxy for it reconstructed
from Slack threads or memory during a status meeting.

| Field | Example | Notes |
|---|---|---|
| Job name | `release_expired_holds` | Matches the legacy procedure/trigger name |
| Risk tier | High | Set at intake per `docs/02-sequencing-and-prioritization.md` |
| Business criticality | Revenue-critical | Set by product owner, not engineering |
| Testing tier | Tier 1 — full comparison | Per `docs/03-review-standards.md` |
| Owner | (engineer name) | One named owner, always — never "the team" |
| Reviewer (assigned in advance) | (reviewer name) | Per `docs/05-onboarding-new-engineers.md`'s "no ad hoc reviewer" rule |
| Status | In review | One of: Not started / In progress / In review / Blocked / Dev-and-testing-complete |
| `REQUIRES_DECISION` findings | `sequence_identity` (resolved: ObjectId), `multi_table_transaction` (resolved: explicit session) | Every finding listed, with its resolution, or owner + date while still open. None open at dev-and-testing-complete |
| Known remaining differences from Oracle | `detail` field byte-length; sequence gap on retry | Per `docs/03-review-standards.md` point 5 — honestly listed, not hidden |
| Rollback procedure documented? | Yes — see job's `examples/` entry | Required before "dev-and-testing-complete" |
| Escalations raised | 1 (stock-lock retry behavior, resolved 2026-12-18) | Cross-reference the risk register |
| Dependencies | None blocking | Tables/jobs this depends on or is depended on by |
| Date entered queue | 2026-12-01 | |
| Date dev-and-testing-complete | 2026-12-22 | Blank until genuinely all four properties are met |

## Status definitions

- **Not started** — in the queue, not yet assigned.
- **In progress** — assigned, translation/testing underway.
- **In review** — a PR exists, reviewer assigned, checklist being worked
  through.
- **Blocked** — cannot proceed without an external decision or
  dependency; must have a corresponding risk-register entry, never
  "blocked" with no record of why.
- **Dev-and-testing-complete** — all four properties from
  `docs/01-program-overview.md` are met. This status is never set
  partially.
