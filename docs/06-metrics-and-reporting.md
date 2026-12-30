# Metrics and Reporting

## What actually gets tracked

| Metric | Why it matters | Why it's not gamed |
|---|---|---|
| Conversions dev-and-testing-complete per month | The headline cadence number stakeholders see | "Complete" means all four properties in `docs/01-program-overview.md` — there's no partial-credit version of this number to inflate it |
| Open `REQUIRES_DECISION` findings, by age | Surfaces decisions quietly piling up unresolved | Reported with age buckets (0–3 days, 4–7, 8+), not just a total — a total alone hides whether old ones are accumulating |
| Behavior-test comparison pass rate against Oracle, by tier | Quality signal independent of raw conversion count | Tracked per-tier (see `docs/03-review-standards.md`) so a program that's quietly shifting Tier 1 jobs into Tier 2 to save testing effort would show up as a tier-mix change, not hidden inside one blended number |
| Escalations raised, by category | Health signal for the escalation process itself | A month with zero escalations is investigated, not celebrated — it more often means engineers stopped escalating than that nothing went wrong, per `docs/04-risk-escalation.md`'s framing |
| Time from "assigned" to "dev-and-testing-complete," by risk tier | Capacity planning input | Tracked by tier specifically because blending High and Low tier timing produces a number that's true of nothing — a 3x gap between tiers is expected and informative, not a problem to average away |

## What deliberately does NOT get tracked as a headline metric

- **Lines of code converted.** Rewards verbose, not correct, translation.
- **Number of PRs merged.** Rewards splitting work into more, smaller PRs
  for the appearance of throughput, not actual conversions completed.
- **Individual engineer conversion counts, reported upward.** Tracked
  internally for workload balancing, never reported to stakeholders as a
  per-person leaderboard — this specific framing is what keeps review
  rigor (docs/03-review-standards.md) from quietly eroding under
  pressure to individually look fast.

## Reporting cadence and honesty

- **Weekly, to the team**: the full tracker (`templates/conversion-tracker-template.md`),
  visible to everyone, including blocked and at-risk items — not a
  filtered view.
- **Monthly, to stakeholders**: the headline cadence number, the tier-mix
  breakdown, and — explicitly, every month, not only when something's
  wrong — the current open escalations and their age. A stakeholder
  update that only ever reports good news trains stakeholders to
  discount it the first time something actually goes wrong and they
  learn it wasn't the first warning sign, just the first one reported.
- **An at-risk cadence miss is reported as soon as it's likely**, per
  `docs/04-risk-escalation.md`, not smoothed into the next monthly report
  as if it were always expected.
