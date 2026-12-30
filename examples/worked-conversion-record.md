# Worked Example: `release_expired_holds`

This takes one sample job through the playbook after the fact, using the
migration in `oracle-to-mongo-migrator`'s `examples/holds-run/`. It's the best
illustration I have of why the process looks the way it does.

The code, the failures and the test results are real. The tracker row, register
entries and escalation show how the process would record them. The job itself is
a sample written for the migrator, not one from a legacy system: its table
definitions are made up, and the same model wrote the code and the tests.

## Intake

The scan on `release_expired_holds.sql` found row locking, a savepoint,
sequences and writes to several tables (holds, stock, refunds, release log).
The job affects customer inventory and refunds, so it's **High risk, revenue
critical** (`docs/02-sequencing-and-prioritization.md`), sequenced early, with
**Tier 1** testing.

## Tracker row

| Field | Value |
|---|---|
| Job name | `release_expired_holds` |
| Risk tier | High |
| Business criticality | Revenue-critical |
| Testing tier | Tier 1: full comparison |
| Status | In review (not done: open decisions have no owner or date yet) |
| `REQUIRES_DECISION` findings | `multi_table_transaction` (partly open: transaction added; size against MongoDB's 60s default limit, and callers that rely on the commit, undecided), `row_locking` (partly open: stock lock is now write-before-read with a 30s retry limit; product owner still to accept that; other writers and readers of `lock_version` still to be confirmed), `savepoint` (open: replaced by writing the status back), `sequence_identity` (open: counters or ObjectId, gaps on retry) |
| Known differences from Oracle | `detail` byte length (multibyte SKUs); gap in refund IDs after a retry; a stock row busy for over 30s fails the run |
| Rollback procedure documented? | Not yet |

## What happened

**Behavior tests caught it.** The first translation compiled, had a
`TODO(migration)` comment for every flagged decision and passed the migrator's
`check`. A quick review would have passed it. It used `PROPAGATION_NEVER`, so the
whole job ran with no transaction. A failure halfway would have left holds
released and stock moved, with nothing to roll back.

That's why `docs/03-review-standards.md` keeps "the check passed" apart from "the
reviewer confirmed it", and gives transaction scope its own item. Back then,
`check` only looked at the class name, `TODO`s and compilation. It now rejects
that setting, and a multi-table job with no transaction, but it still can't tell
whether the transaction covers the right writes.

**Testing proved the fix.** Against real MongoDB, 7 of 22 behavior tests failed
at first. After the fixes (the job starts its own transaction, and a busy stock
row is locked by writing before reading, with up to 30 seconds of retries), 23 of
23 passed. Against real Oracle (23 Free, in a container), 19 of 21 passed, and the
two differences are written down (checklist item 5).

**This would have been escalated the same day.** An unexpected difference from
Oracle goes to the tech lead, and the job can be paused in review
(`docs/04-risk-escalation.md`).

**Open items stay open.** They're listed on the tracker row, and a deadline
doesn't close them (`docs/01-program-overview.md`). Until each is decided, checklist item 1 fails and the job
isn't done. It also needs a rollback procedure before cutover.

## Risk register entries

| Date raised | Category | Description | Resolution |
|---|---|---|---|
| (conversion start) | Business decision needed | Should stock locking wait like Oracle, or give up after retrying? | Open, with product owner. For now: 30s retry limit and a `lock_version` field, recorded as a known difference |
| (during review) | Business decision needed | A `detail` field over 200 bytes (multibyte SKU) fails in Oracle but succeeds in Java. Is that OK? | Open, with product owner. Real column length needs confirming first |
| (during review) | Business decision needed | Is an extra gap in sequence numbers after a retry OK? | Open, with product owner |

## What a new engineer should take from it

This is the walkthrough for week one (`docs/05-onboarding-new-engineers.md`). The
job isn't complicated, but the failure really happened: a mechanical check passed
broken code, behavior tests caught it, and the tracker and register keep the
remaining gaps where people can see them.
