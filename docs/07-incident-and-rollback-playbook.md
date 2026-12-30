# Incident and Rollback Playbook

## When a converted job misbehaves in production

Real incidents get a real write-up with a root cause and actions, in the same
format as `resilient-order-pipeline`'s `docs/postmortems/`. Before that comes a
faster question: do we roll back?

## First response

1. **Is there lost data, wrong data or a duplicate side effect** (a refund for
   the wrong amount, a payment applied twice)?
   Stop the job and roll its cutover group back to Oracle (see "Rollback
   mechanics" below). Don't try to patch forward under pressure. Tier 1 testing
   is meant to prevent this, and if it happened anyway, the old path we
   understand is safer than a rushed fix.
2. **Is it cosmetic** (a log message format, a non-critical field filled
   differently)?
   It can usually stay live. Fix it on the normal schedule and record it as a
   known difference (`docs/03-review-standards.md`).
3. **Not sure?**
   Treat it as case 1. An unneeded rollback delays the cutover. Calling a real
   data problem cosmetic is much worse.

## Rollback mechanics

- **Roll back the whole cutover group** (`docs/08-cutover.md`). Rolling back one
  job would split ownership of shared data.
- The Oracle job stays in place until the new one has run in production, with its
  bake checks passing, for the whole bake period: 30 days for Tier 1 and 14 for
  Tiers 2 and 3 by default, and at least five successful runs. Tier 1 also needs
  a full business cycle. `docs/08-cutover.md` covers jobs that run rarely.
- Draft each job's rollback steps when you convert it, complete them for the
  group and rehearse them before cutover. This is a cutover requirement rather
  than one of the four "done" points (`docs/01-program-overview.md`), since it's
  about recovery.

## Data written since cutover

Switching the code back isn't enough. Anything written to MongoDB since cutover,
by the job or by an application that moved with it, is missing from Oracle. Run
the old job against stale tables and it may skip work or repeat it, like issuing
a refund twice. So:

1. **Stop every writer** of the group's data, jobs and applications.
2. **List every change since cutover**, including things that already left the
   database (payments, refunds, messages, IDs handed out).
3. **Copy those changes into Oracle**, and move sequences past any IDs already
   used. Decide beforehand which triggers should fire on those rows so nothing
   happens twice.
4. **Check the two agree**, then point applications back and turn the old job
   back on.

The group's rollback steps say how to do 2 to 4. If a job's writes can't be
traced or copied back, it doesn't have a rollback yet.

## Postmortems

Every case 1 incident gets a full postmortem, even if caught before a customer
noticed:

- Summary, impact, root cause, what went well, what went poorly, and actions with
  named owners.
- It must answer: did the migrator's scan flag this risk, and if so, why did
  review miss it? The answer is nearly always that the checklist wasn't followed
  (fix the process) or the scan has no rule for it (add one to the migrator's
  registry, see its ADR-0002).
- Once resolved, file it under `examples/` with anything sensitive removed, so
  new joiners learn from it (`docs/05-onboarding-new-engineers.md`).
  `oracle-to-mongo-migrator` turns its own bugs into regression
  tests for the same reason.
