# Sequencing and Prioritization

## The queue is not FIFO, and it's not "easiest first"

Both of those feel fair and both produce the wrong outcome. FIFO ignores
risk entirely — a trivial read-only job and a job that moves money both
wait their turn equally, which means a genuinely risky job can sit
untouched for months while the team works through a backlog of safe
ones, and risk discovery (the whole point of doing this work carefully)
gets pushed to the end of the program instead of distributed across it.
"Easiest first" produces a dashboard that looks great for months and then
cliffs hard once only the structurally hard jobs are left, with the team
having built the least practice on exactly the category of work that
needs it most.

## The actual sequencing rubric

Each job entering the queue gets scored on two independent axes, not
blended into one number (blending hides which axis is driving the
priority, which matters for how a blocked job gets unblocked):

**Risk tier** — pulled directly from `oracle-to-mongo-migrator`'s
registry categories (see `docs/03-review-standards.md`), not assessed
freehand:
- **High**: contains any `REQUIRES_DECISION`-severity category
  (sequence identity, autonomous transactions, trigger bodies,
  multi-table transactions, savepoints, row locking, ROWID usage,
  external package calls).
- **Medium**: contains only `REVIEW`-severity categories (bulk
  operations, MERGE upserts, date truncation, month arithmetic,
  fixed-scale numbers, empty-string comparisons, `DECODE`, `NOT IN`
  subqueries).
- **Low**: the deterministic scan returns nothing.

**Business criticality** — set by the product/stakeholder side, not
engineering, using three tiers: revenue/compliance-critical,
operationally important but not revenue-critical, and low-impact/legacy
(candidates for deprecation rather than conversion at all — see below).

## Sequencing rule

- **High risk + high criticality jobs go first**, deliberately, while the
  team has the most bandwidth and the least conversion fatigue — not
  last, as the "hard stuff at the end" instinct suggests. Early high-risk
  conversions also produce the real examples that make
  `docs/05-onboarding-new-engineers.md` concrete rather than theoretical.
- **Low risk + low criticality jobs are a standing pool**, not sequenced
  individually — used to fill schedule gaps (an engineer between
  higher-risk assignments, a sprint with unexpected slack) and to give
  newer engineers early wins per the onboarding plan.
- **Medium-risk jobs fill the middle of the program**, sequenced loosely
  by team bandwidth rather than a strict formula.
- **A job with no identifiable owner on the legacy side gets flagged, not
  skipped.** If nobody can explain what a job does or why, that's a
  signal it might be a deprecation candidate, not a conversion candidate
  — escalate per `docs/04-risk-escalation.md` rather than silently
  converting something that may not need to exist anymore.

## Dependency mapping

Before sequencing, every job gets checked for:
- **Data dependencies** — does it read/write tables another in-flight
  conversion also touches? If so, sequence them together or with an
  explicit ordering, never in parallel with unclear precedence.
- **Trigger dependencies** — a job's deterministic scan flags
  `trigger_body` risk when it depends on being invoked as a trigger; the
  table(s) it's attached to need their conversion status tracked
  alongside it, not treated as a separate, unrelated item.
- **Upstream/downstream job dependencies** — does another legacy job
  consume this one's output in a format-sensitive way? That consuming
  job's conversion timeline needs to be considered before converting the
  producer.

This mapping is maintained in the risk register
(`templates/risk-register-template.md`), not re-derived from memory
every planning cycle.
