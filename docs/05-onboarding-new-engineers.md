# Onboarding New Engineers

## Goal

A new engineer ships their first reviewed, merged conversion within their
first two weeks — not because the work is trivial, but because the
onboarding path is deliberately structured to get them there with real
support, not by assigning easy work indefinitely.

## Week 1

- **Day 1–2: read, don't code.** Read this playbook in full, plus
  `oracle-to-mongo-migrator`'s `docs/DESIGN.md` and its 5 ADRs — the goal
  is understanding *why* the process and the tool are shaped the way
  they are, not memorizing steps. Pair with a tech lead to walk through
  one real example end to end, using
  `examples/worked-conversion-record.md` as the concrete walkthrough.
- **Day 3–5: shadow a live conversion.** Sit with another engineer
  (not necessarily the tech lead) while they work a real Tier 3
  (low-risk) job from the standing pool, through to review and merge.
  The new engineer doesn't drive, but asks questions at every step —
  especially "why did the scan flag that" and "why did you choose that
  identity strategy."

## Week 2

- **A Tier 3 job from the standing pool, assigned individually.** Low
  risk by design (per `docs/02-sequencing-and-prioritization.md`'s
  sequencing rule, exactly this kind of job exists specifically to give
  newer engineers early, real wins) — but reviewed with the full
  checklist from `docs/03-review-standards.md`, not a lighter bar. The
  standard doesn't change for a first conversion; only the risk tier of
  the job assigned does.
- **A reviewer is assigned in advance**, not found ad hoc when the PR is
  ready — removes a common first-conversion friction point (a PR sitting
  unreviewed because nobody was explicitly on the hook for it).

## By end of week 2

- First conversion merged, or in final review with a named blocker and
  owner if not.
- The new engineer has a risk-register entry of their own, if they
  escalated anything — proof the escalation path isn't just theoretical
  from their very first conversion.

## What onboarding deliberately does NOT do

- **Does not start with a Tier 1 (full-comparison) job.** Not because a
  new engineer can't handle complexity, but because the behavior-testing
  infrastructure (containerized Oracle comparison, concurrent-session
  edge cases) has its own learning curve that's better separated from
  learning the core conversion workflow.
- **Does not treat the onboarding checklist as optional for an
  experienced hire.** An engineer who's done similar migration work
  elsewhere still reads this playbook and shadows a live conversion —
  the tool's specific registry categories and this program's specific
  review bar aren't assumed knowledge just because the general skill is
  familiar.

See `templates/onboarding-checklist-template.md` for the literal
day-by-day checklist a tech lead runs through with each new engineer.
