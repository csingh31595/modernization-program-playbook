# Metrics and Reporting

## What I track

| Metric | Why | What keeps it honest |
|---|---|---|
| Conversions dev-and-testing-complete per month | The headline number for stakeholders | "Complete" means all four points in `docs/01-program-overview.md`. There's no partial credit |
| Jobs past dev-and-testing: awaiting cutover, in bake, decommissioned (retired listed separately) | Shows finished work reaching production | A growing cutover queue can't hide behind the monthly number |
| Open `REQUIRES_DECISION` findings, by age | Shows decisions piling up | Bucketed as 0–3, 4–7 and 8+ days, so old ones stand out |
| Oracle comparison pass rate, by tier (Tier 1 at review and cutover, Tier 2 at cutover) | Quality, separate from volume | If jobs drift from Tier 1 to Tier 2 to save effort, the tier mix shows it (`docs/03-review-standards.md`) |
| Escalations raised, by category | Whether escalation is working | A month with zero escalations is investigated, not celebrated. It more likely means people stopped escalating than that nothing went wrong |
| Time from assigned to dev-and-testing-complete, by risk tier | Capacity planning | Averaging High and Low together gives a number that describes neither |

## Setting the monthly target

The engineering manager agrees it with stakeholders, using measured time per risk
tier, the mix in the queue and team capacity. Revisit it each quarter, or sooner
if the mix changes. Until there's real data, call it an estimate.

## What I don't use as headline numbers

- **Lines of code converted.** Rewards long code, not correct code.
- **PRs merged.** Rewards splitting work to look busy.
- **Conversions per engineer.** Used quietly for balancing workload, never shown
  to stakeholders as a leaderboard. Otherwise people rush, and review quality
  goes first.

## Reporting

- **Weekly, to the team:** the full tracker
  (`templates/conversion-tracker-template.md`), blocked and at-risk items
  included.
- **Monthly, to stakeholders:** the headline number, the tier mix, and every
  time, the open escalations and their age. If updates only ever carry good news,
  nobody believes the first bad one was caught early.
- **A likely miss gets reported when it looks likely**
  (`docs/04-risk-escalation.md`), not folded into next month's report.
