# Review Standards

## Compiling and passing its own tests isn't enough

The reviewer's job is to catch code that looks right and is quietly wrong. So the
checklist is weighted toward what a quick read would miss. The compiler and the
basic tests already handle the obvious things.

## The checklist

All of these pass before merge, and each is ticked off on the tracker row.

1. **Every `REQUIRES_DECISION` finding is resolved**, not translated around.
   During review a decision can wait, with a named owner and a date, but the job
   can't merge until it's made. `oracle-to-mongo-migrator`'s `check.py` helps: it
   checks that each category has at least one `TODO(migration)` comment, plus the
   class name, compilation and transaction use. It only matches by category, so
   one comment can cover several findings. The reviewer still reads each finding.
   When a decision is made, update the comment to say what was decided, but keep
   the `TODO(migration): [category]` marker or `check` will fail.
2. **Transaction scope matches the original.** If the scan flagged
   `multi_table_transaction`, confirm the code really wraps those writes in a
   MongoDB transaction. This is one of the costliest mistakes to make, and it
   compiles fine and passes a narrow unit test. The sample job in
   `examples/worked-conversion-record.md` did exactly that.
3. **Identity strategy is a choice, not a default.** Each `sequence_identity`
   finding records whether it's ObjectId or a counter collection, and why.
4. **Tested at the right tier** (below), not only against hand-picked inputs.
5. **Remaining differences from Oracle are written down.** A conversion with zero
   noted differences from Oracle after real behavior testing is *more* suspicious
   than one with two or three honestly described edge cases. It usually means the
   tests weren't tough enough, not that the translation is unusually good.
6. **No test was weakened to get a pass.** If you can't tell whether a failing
   test was fixed or just loosened, block the review. The migrator's `guard.py`
   shows what changed, but only if the tests were recorded with `guard --record`
   before their first run. The author attaches its output to the review.

## Testing tiers

Not every job needs the same testing, and getting this right is what makes the
pace possible. If more than one tier applies, use the highest.

| Tier | When it applies | Required testing |
|---|---|---|
| **1: full comparison** | Touches money or inventory, or has an external contract (an API consumer, a partner integration) | Unit tests for every branch, plus comparison with real Oracle in a container, including concurrent sessions |
| **2: behavior tests, Oracle comparison at cutover only** | Any finding or raised risk, with none of the above | Unit tests for every branch and each flagged risk, against a real MongoDB (no mocks) |
| **3: standard unit tests** | No findings, no raised risks, no exposure | Normal unit test coverage, no live comparison required |

The tier is set at intake (`docs/02-sequencing-and-prioritization.md`) and
written on the tracker row, so reviewers don't have
to guess. If a later finding raises it, update the row.

## What reviewers don't check

- Style and formatting. That's the linter's job.
- Whether AI-translated code "looks confident". Clean-looking generated code gets
  the same scrutiny as hand-written code.
