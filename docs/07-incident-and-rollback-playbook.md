# Incident and Rollback Playbook

## When a converted job misbehaves in production

This follows the same postmortem discipline as `resilient-order-pipeline`'s
`docs/postmortems/` — a real incident gets a real writeup with a root
cause and action items, not just a quiet fix. The difference here is the
*first* response, before the postmortem: a converted job behaving
unexpectedly needs an immediate decision about whether to roll back,
specific to this program's risk model.

## Immediate response decision tree

1. **Does the misbehavior involve data loss or a duplicate side effect
   (e.g., a payment applied twice, inventory decremented incorrectly)?**
   → Stop the converted job immediately and roll back to the legacy
   Oracle job (see "Rollback mechanics" below). Do not attempt a
   forward-fix under production pressure — this is exactly the scenario
   `docs/03-review-standards.md`'s Tier 1 testing exists to prevent, and
   if it happened anyway, the safest recovery is the well-understood
   legacy path, not a rushed patch to new code.
2. **Is the misbehavior cosmetic or non-destructive (e.g., a log message
   format difference, a non-critical field populated differently)?**
   → Can typically stay on the converted job; fix forward on normal
   timeline, documented as a known difference per
   `docs/03-review-standards.md`'s "known differences" standard.
3. **Unsure which category it is?**
   → Treat as category 1 (roll back) until proven otherwise. The cost of
   an unnecessary rollback is a delayed re-cutover; the cost of treating
   a real data-integrity issue as cosmetic is the exact failure mode this
   whole program exists to prevent.

## Rollback mechanics

- Every converted job retains its legacy Oracle equivalent, not
  decommissioned, until the converted version has run in production
  without incident for a program-defined bake period (default: 30 days
  for Tier 1, 14 days for Tier 2/3) — rollback must always be a real,
  rehearsed option, not a one-way door taken on faith.
- The rollback procedure for each job is written down at conversion time
  (not improvised during an incident) as part of the conversion's
  tracker row — "how do we revert this specific job" is a
  dev-and-testing-complete requirement in practice, even though it's not
  listed as one of the four core properties in
  `docs/01-program-overview.md`, because it's specifically about
  recovery rather than correctness.

## Data written since cutover

Switching back the code is not enough. Whatever the converted job wrote
to MongoDB is missing from Oracle, so rerunning the legacy job against
stale tables could skip work or repeat it, such as issuing a refund
twice. A rollback therefore runs in this order:

1. **Stop the converted job**, and anything else writing the same data.
2. **List what it wrote since cutover**, including side effects already
   seen outside the database (payments, refunds, messages, IDs handed
   out).
3. **Reconcile that into Oracle**, including moving sequences past any
   identifiers already used.
4. **Verify the two agree**, then re-enable the legacy job.

Each job's rollback procedure states how to do steps 2–4, and is
rehearsed before cutover. A job whose writes can't be traced or copied
back doesn't have a rollback option yet.

## Postmortem requirements

Any category-1 incident (data loss or duplicate side effect, whether or
not it was caught before customer impact) gets a full postmortem, in the
same format as `resilient-order-pipeline`'s:

- Summary, impact, root cause, what went well, what went poorly, action
  items with named owners.
- **Specifically must answer**: did the deterministic scan
  (`oracle-to-mongo-migrator`'s registry) flag the relevant risk
  category, and if so, why wasn't it caught in review? This is the
  single most useful question a postmortem in this program can answer,
  because the answer is almost always either "the review checklist
  wasn't actually followed" (a process fix) or "this risk category isn't
  in the registry yet" (an `oracle-to-mongo-migrator` ADR-0002-style
  registry addition) — both are actionable, and distinguishing which one
  happened is the postmortem's actual job.
- Filed in this repo's `examples/` directory (anonymized/generalized as
  needed) once resolved, so it becomes training material for
  `docs/05-onboarding-new-engineers.md`, the same way
  `oracle-to-mongo-migrator`'s own caught bugs became permanent
  regression tests instead of one-off fixes.
