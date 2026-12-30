# Review Standards

## The review bar is not "does it compile and pass its own tests"

A reviewer's job on a converted job is specifically to catch the failure
mode the whole program is organized around preventing: code that looks
right and is quietly wrong. That means the review checklist below is
weighted toward exactly the things a quick glance would miss, not toward
things a compiler or a basic test suite already catches for free.

## The checklist

Every conversion must clear all of these before merge, tracked as
explicit checklist items on the conversion's tracker row:

1. **Every `REQUIRES_DECISION` finding from the deterministic scan is
   resolved** — not silently translated around. While a job is in review
   a decision may be deferred with a named owner and date, but the job
   can't merge or count as done until it is made. This is mechanically checkable (see
   `oracle-to-mongo-migrator`'s `check.py`, which verifies every such
   finding has a matching inline `TODO(migration)` comment, alongside
   checking the class name, compilation, and that a multi-table job runs
   a transaction at all), and the reviewer still reads each one — a
   passing mechanical check confirms the TODO exists, not that the
   decision behind it is actually correct.
2. **Transaction scope matches the original.** If the deterministic scan
   flagged `multi_table_transaction`, the reviewer confirms the generated
   code actually wraps those writes in a real MongoDB session/transaction
   — this is one of the most expensive categories of mistake in a
   migration like this (see `examples/worked-conversion-record.md` for a
   real case), and it's exactly the kind of thing that compiles fine and
   passes a narrow unit test while being wrong.
3. **Identity strategy is explicit, not defaulted.** Any `sequence_identity`
   finding has a documented decision (ObjectId vs. counter collection)
   with the tradeoff written down, not just a value that happens to work
   in the test environment.
4. **Behavior-tested at the right tier** (see below), not just unit-tested
   against hand-picked inputs.
5. **Known remaining differences from Oracle are documented, not hidden.**
   A conversion with zero noted differences from Oracle after real
   behavior testing is a *more* suspicious signal than one with two or
   three honestly described edge cases — it usually means the test
   coverage wasn't adversarial enough, not that the translation is
   unusually perfect.
6. **No test was weakened to make the suite pass.** If a reviewer can't
   tell whether a previously-failing test was fixed or just deleted/
   loosened, that's a blocking review comment, not a nitpick — this is
   exactly what `oracle-to-mongo-migrator`'s `guard.py` exists to make
   mechanically checkable rather than reviewer-memory-dependent.

## Behavior-testing tiers

Not every job needs the same depth of testing — calibrating this
correctly is what keeps the cadence sustainable without cutting corners on
the jobs that actually need rigor:

| Tier | When it applies | Required testing |
|---|---|---|
| **Tier 1 — full comparison** | Touches money, inventory, or anything with an external contract (an API consumer, a partner integration) | Unit tests covering every branch, plus a behavior comparison against real Oracle in a containerized environment, including concurrent-session edge cases |
| **Tier 2 — behavior tests, no live comparison** | Any `REQUIRES_DECISION` or `REVIEW` finding, but no money/inventory/external-contract exposure | Unit tests covering every branch and the specific flagged risk, run against a real MongoDB instance (not mocked) |
| **Tier 3 — standard unit tests** | Low-risk jobs (clean scan result) | Standard unit test coverage; no mandated live comparison |

A job's tier is set when it enters the queue (per
`docs/02-sequencing-and-prioritization.md`'s risk scoring) and recorded
on its tracker row — a reviewer should never have to guess which tier
applies.

## What reviewers are explicitly NOT checking

- Code style/formatting (a linter's job, not a reviewer's).
- Whether the AI-assisted translation "looks confident" — confidence
  isn't a signal of correctness, and reviewers are specifically asked not
  to let clean-looking generated code lower their scrutiny relative to
  hand-written code.
