# Worked Example: `release_expired_holds`

A real conversion mapped onto this playbook's process after the fact,
using the actual migration documented in `oracle-to-mongo-migrator`'s
`examples/holds-run/`. This is the single best illustration of why the
process is shaped the way it is — nearly every doc in this playbook
exists because of a version of what happened here.

The code, the failures and the test results are real. The tracker row,
risk register entries and escalation show how the process would record
them.

## Intake and sequencing

Per `docs/02-sequencing-and-prioritization.md`: the deterministic scan on
`release_expired_holds.sql` returned risks including row locking, a
savepoint, sequences, and multi-table writes (holds, stock, refunds, and
the release log). Combined with
business criticality (directly affects customer-facing inventory and
refunds), this job was scored **High risk / Revenue-critical** and
sequenced early, with **Tier 1 — full comparison** testing assigned per
`docs/03-review-standards.md`.

## Conversion tracker row (as it would appear)

| Field | Value |
|---|---|
| Job name | `release_expired_holds` |
| Risk tier | High |
| Business criticality | Revenue-critical |
| Testing tier | Tier 1 — full comparison |
| Status | In review (not dev-and-testing-complete: open decisions have no named owner or date yet) |
| `REQUIRES_DECISION` findings | `multi_table_transaction` (resolved: explicit MongoDB transaction), `row_locking` (stock lock changed to write-before-read with a 30s retry limit; difference remains), `savepoint` (open — replaced by writing the status back), `sequence_identity` (open — counters vs. ObjectId, gaps on retry) |
| Known remaining differences from Oracle | `detail` field byte-length (multibyte SKUs); refund ID sequence gap after a retry; a stock row busy for more than 30s fails the run |
| Rollback procedure documented? | Not yet |

## What actually happened, mapped to this playbook

**Behavior tests caught the gap before an incident, not after.** The
first translation compiled, had a `TODO(migration)` comment for every
flagged decision, and passed `oracle-to-mongo-migrator`'s mechanical
`check` — by the letter of a shallow review, it looked done. It used
`PROPAGATION_NEVER`, which silently runs the whole job with no
transaction at all. A failure partway through would have left holds
released and stock already moved, with no rollback — exactly the "looks
right, compiles, passes a shallow check, quietly wrong" failure mode
`docs/01-program-overview.md` names as the single most expensive one this
process exists to prevent.

This is also the concrete reason `docs/03-review-standards.md` separates
"the mechanical check passed" from "the reviewer confirmed it", and lists
transaction scope as its own checklist item. At the time, `check` verified
the class name, `TODO` comments and compilation only. It now also rejects
that setting and a multi-table job with no transaction, but it still does
not show that the transaction covers the right writes.

**Tier 1 testing is what actually proved the fix.** Behavior tests
against real MongoDB initially showed 7 of 22 failing. After the fixes
(the job now starts its own transaction; a busy stock row is locked by
writing to it before reading, with retries for up to 30 seconds), 23 of
23 passed, and comparison against real Oracle (23 Free, containerized)
showed 19 of 21 passing — with the two remaining differences documented,
not hidden, per checklist item 5.

**This would have been a risk-register entry and an escalation in
real time.** Per `docs/04-risk-escalation.md`'s table: "a behavior-test
comparison against Oracle reveals a difference nobody anticipated" →
escalate to tech lead same day, pause "in review" status until resolved.

**The open items didn't get silently closed.** Per
`docs/01-program-overview.md`'s definition of "done" — all four
properties, not three of four — this job's open decisions stay listed on
its tracker row, not resolved by default because a deadline arrived.
Until each decision is made, checklist item 1 isn't met and the job isn't
done. The rollback procedure also still needs writing.

## Risk register entries (as they would appear)

| Date raised | Category | Description | Resolution |
|---|---|---|---|
| (conversion start) | Testing scope | Should stock-row locking wait like Oracle, or fail after a bounded retry? | Bounded retry, 30s limit; added `lock_version` field — documented as a known behavioral difference, not resolved to full parity |
| (during review) | Business decision needed | Is a `detail` field over 200 bytes (multibyte SKU) acceptable to succeed in Java where Oracle would fail the run? | Open — deferred to product owner, real column byte-length needs confirming first |
| (during review) | Business decision needed | Is an extra sequence-number gap after a retry acceptable? | Open — deferred to product owner |

## What this example teaches a new engineer

This is exactly the case referenced in
`docs/05-onboarding-new-engineers.md`'s week-1 walkthrough — not because
it's simple, but because it's real: it shows a mechanical check passing
on genuinely broken code, behavior tests catching it, and what a program
process (tracker, risk register, escalation) needs to record so that the
remaining gaps stay visible rather than quietly resolved off to the side.
