# Risk Escalation

## The idea

If you're stuck or unsure, raise it within a day. A false alarm costs a
15-minute chat. A real risk left alone for two weeks costs a missed commitment
that nobody saw coming.

## What to escalate, and to whom

| Situation | Escalate to | Within |
|---|---|---|
| A `REQUIRES_DECISION` finding needs a business or product call (is an extra sequence-number gap on retry OK?) | Product owner for that area | 1 business day of finding it |
| A conversion depends on another that now looks likely to slip | Tech lead, to re-order | Same day |
| A legacy job has no owner or no documented purpose | Tech lead and engineering manager together | 1 business day |
| Testing against Oracle shows a difference nobody expected | Tech lead; the conversion may be paused in review until it's sorted | Same day, without waiting for the status meeting |
| We're likely to miss the monthly target by more than 10% | Engineering manager, to tell stakeholders | As soon as it looks likely |
| A team that owns a consuming system isn't responding | Engineering manager | After 2 business days of silence |

The product owner replies within 3 business days, with a decision or a date for
one. Open decisions block merge, so if that passes, the tech lead takes it to the
engineering manager.

## Escalating isn't blame

An engineer who raises a risk early is doing their job, and the team needs to
hear that said. Once people think escalating makes them look bad, they stop, and
problems show up later when they cost more.

## Keeping a record

Each escalation gets a line in the risk register
(`templates/risk-register-template.md`) when it's raised, not rebuilt later for a
retro. It's the same habit as the "Recorded runs" section in
`resilient-order-pipeline`'s chaos test log. Notes written at the time can be
trusted. Notes written afterwards tend to smooth over the details that mattered.
