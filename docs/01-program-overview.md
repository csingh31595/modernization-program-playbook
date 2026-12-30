# Program Overview

## What this program is

A sustained effort to convert a legacy Oracle PL/SQL batch-job estate to
Java/Spring/MongoDB, run as an ongoing program rather than a single
project — new jobs keep entering the queue as the legacy system is
mapped out in more detail, and the team's job is to maintain a
predictable, sustainable conversion rate while that happens, not to hit
one deadline and stop.

## What "done" means for a single conversion

Dev-and-testing-complete, specifically meaning all four of the following
— not three out of four:

1. **Translated** — the Java/MongoDB equivalent exists and compiles.
2. **Flagged** — every structural ambiguity the migration tool's
   deterministic registry or the engineer's own read of the source
   surfaced has been resolved with an explicit decision. Until then it
   is logged as an open item in the conversion's tracker row (see
   `templates/conversion-tracker-template.md`) — never silently dropped —
   and the job isn't done.
3. **Tested against real behavior**, not just compiled — unit tests at
   minimum; a behavior comparison against the original Oracle job for
   anything touching money, inventory, or anything else where "close
   enough" isn't actually close enough (see
   `docs/03-review-standards.md` for exactly which jobs need this tier).
4. **Reviewed** by someone other than the author, against the standard
   in `docs/03-review-standards.md` — not a rubber-stamp approval.

A conversion that's translated and compiles but skips 2–4 isn't "90%
done" — it's not done, and tracking it as anything else is how a program
quietly accumulates technical debt that looks like progress on a
dashboard.

## The four properties this whole process protects

Everything in this playbook — sequencing, review standards, escalation,
metrics — exists to protect these four things, in this priority order
when they conflict:

1. **No silent behavior change.** The single most expensive failure mode
   in this kind of migration is a converted job that looks right,
   compiles, passes a shallow test, and is subtly wrong in a way that
   doesn't surface until a specific edge case hits production months
   later. (This isn't hypothetical — see `examples/worked-conversion-record.md`
   for a real case: a translation that ran with no transaction, compiled
   and passed the mechanical check, and was caught only by behavior
   testing.)
2. **A sustainable, predictable cadence.** A monthly conversion target
   only means something if it's still being met six months from
   now — a process that burns out the team to hit a number for one
   quarter isn't actually working.
3. **Knowledge that survives any one person leaving.** Every conversion's
   open decisions, every escalation, every onboarding step is written
   down specifically so the program doesn't depend on any one engineer's
   memory.
4. **Visible, honest progress reporting.** Stakeholders get an accurate
   picture of where the program actually stands, including what's
   blocked and why — not a dashboard that only ever shows green.

## Who this playbook is for

A tech lead or engineering manager running (or about to run) a
similar-shaped migration program, and any engineer joining one who wants
to understand the process beyond "convert this file" before their first
week is over.
