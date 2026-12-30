# Cutover

Dev-and-testing-complete (`docs/01-program-overview.md`) means a job is ready to
switch over. This page is how to get it into production.

## What moves together

You cut over a **group**: the job, every other job that reads or writes the same
data, and every application that does. The dependency mapping in
`docs/02-sequencing-and-prioritization.md` tells you where the line is. If the
group is too big to switch at once, it isn't ready. Running Oracle and MongoDB
side by side for good needs its own design, which isn't covered here.

## Before cutover

- Every job in the group is dev-and-testing-complete.
- Every application has an owner and works with MongoDB and the agreed data
  model.
- The group's rollback steps are written and rehearsed
  (`docs/07-incident-and-rollback-playbook.md`).
- A timed run at production volume, in production's time zone, fits the batch
  window, with each transaction inside MongoDB's time limit. Check its results
  too, especially dates around day and month ends.
- The bake checks are defined (see the end of this page).
- Whatever the migration reports ask for is in place: indexes, seeded counters,
  transaction settings.

## Moving the data

1. Load the group's data into MongoDB and reconcile it: row counts, money and
   quantity totals, spot checks on dates and nulls.
2. Keep the copy current until the switch, or plan a window where writes stop for
   a final load.
3. Seed counters from the live Oracle sequences at the final load, not the first.

## Parallel run

Oracle stays the system of record. For each comparison:

1. Take a fresh snapshot of Oracle just before the job runs, all tables as of the
   same point (one SCN), and load it into a throwaway MongoDB database.
2. Run both jobs with the same parameters.
3. Compare, then drop the MongoDB copy.

Nothing else writes to the copy, and the new job sends no payments, messages or
anything else outside the database. Other Oracle sessions may change data during
a run and cause differences. Each one still needs explaining.

| Testing tier | Parallel runs |
|---|---|
| Tier 1 | At least five, covering a full business cycle (a month end, if the job behaves differently then) |
| Tier 2 | At least five |
| Tier 3 | Optional |

For jobs that run weekly or less, don't wait for the schedule. Run them on saved
or restored data, one run per past business date. The bake period can't be
replayed, so the tech lead and product owner can agree fewer than five live runs
(at least one) and note the number on the tracker. Tier 1 still covers a full
cycle.

An unexplained difference stops the cutover and gets escalated
(`docs/04-risk-escalation.md`). Known differences are checked against what was
written down.

## Sign-off

Before switching, the tech lead confirms all of the above. If the group has
revenue or compliance critical jobs, the product owner also approves, after
seeing the known differences. Record both on the tracker.

## The switch

1. Turn off the old schedules, stop writes to the data, and confirm nothing is
   running.
2. Run the final load and reconcile.
3. **Go or no-go.** If it doesn't reconcile, turn the old side back on and stop.
   The new system hasn't written anything yet.
4. Point applications at MongoDB and enable the new jobs.
5. **Go or no-go.** Check the first run and the applications by hand. If
   something's wrong, roll back.

The tech lead makes both calls. If in doubt, it's a no-go.

## After the switch

The bake period starts (`docs/07-incident-and-rollback-playbook.md`). Quiet
doesn't prove anything is working, so agree these for each group before you
switch:

- **What gets checked:** each run happened and succeeded, record counts, money
  and quantity totals, error rates.
- **How often**, and who reads the results.
- **Who can call a rollback:** the tech lead, or a named stand-in who can be
  reached whenever the jobs run.

Decommission the old jobs only when the bake period ends with those checks run
and passing.
