# Sequencing and Prioritization

## Why not first-in-first-out, or easiest first

Both feel fair and both go wrong. First-in-first-out ignores risk, so a
read-only job and a job that moves money wait the same, and a risky one can sit
for months. Easiest first looks great for a while, then stalls when only the hard
jobs are left and the team has had no practice on them.

## How a job is scored

Each job gets two priority scores. I keep them separate, because a single blended
number hides why something is urgent, and that matters when it gets blocked.

**Risk tier** comes from the categories in `oracle-to-mongo-migrator`'s scan, not
from gut feel:

- **High:** any `REQUIRES_DECISION` category (sequence identity, autonomous
  transactions, trigger bodies, multi-table transactions, savepoints, row
  locking, ROWID usage, external package calls).
- **Medium:** only `REVIEW` categories (bulk operations, MERGE upserts, date
  truncation, month arithmetic, fixed-scale numbers, empty-string comparisons,
  `DECODE`, `NOT IN` subqueries).
- **Low:** the scan finds nothing, and neither the translator nor the engineer
  has raised a risk.

The scan is only the floor. If the translator or an engineer finds a risk, the
tier goes up: to High if it needs a decision, otherwise Medium. It can go up
later but never down. A clean scan only means the fixed rules matched nothing.
They match text, and there's no rule for things like `EXECUTE IMMEDIATE`, a
`COMMIT` inside a loop, `WHEN OTHERS` or an unqualified procedure call.

**Business criticality** is set by the product side, not engineering:
revenue or compliance critical, important but not revenue critical, or
low-impact/legacy.

**Exposure** is recorded separately at intake, as yes or no, because the scan
can't tell. Does the job touch money or inventory, or have an external contract?
If yes, it goes to testing Tier 1 (`docs/03-review-standards.md`).

## Sequencing rule

- **Order by risk tier, then by criticality.** High-risk jobs go first, while the
  team has the most energy. Leaving the hard ones to the end is tempting and a
  mistake. Doing them early also gives new joiners real examples to learn from
  (`docs/05-onboarding-new-engineers.md`).
- **Low risk, low criticality jobs form a standing pool.** They fill gaps between
  harder work and give newer engineers early wins.
- **Low-impact or legacy jobs are checked for retirement first**, whatever their
  risk tier.
- **A job nobody owns gets flagged, not skipped.** If no one can say what it does
  or why, it may not need converting at all. Escalate it
  (`docs/04-risk-escalation.md`).

## Retiring a job

The product owner decides, and the tech lead confirms nothing uses the job's
output. Switch its schedule off for at least one full business cycle before
removing it, so it's easy to turn back on. Note the reason on the tracker row and
mark it Retired. It doesn't count as a conversion.

## Dependency mapping

Before ordering the queue, check each job for:

- **Shared data.** Does another conversion in flight read or write the same
  tables? Then do them together, or agree the order.
- **Triggers.** A `trigger_body` finding means the job depends on being run as a
  trigger. Track the tables it hangs off along with it.
- **Upstream and downstream jobs.** If another job reads this one's output and
  cares about the format, plan its timing before converting this one.
- **Behavior in the database.** For every table the job writes, list triggers,
  constraints, foreign keys, cascades and column defaults. None of that is in the
  job's source and MongoDB won't do it for you, so each one needs a decision.

The mapping lives in the risk register
(`templates/risk-register-template.md`), so nobody has to rebuild it from memory
each planning cycle.

## Shared data model

Before translating jobs that share data, agree on collections, field names, types
and counters, and record them with the mapping. Two translations done separately
can easily name the same field differently. Applications using that data follow
the same definitions, and each one has an owner on the tracker
(`templates/conversion-tracker-template.md`).
