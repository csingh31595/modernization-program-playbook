# Risk Escalation

## The principle

An engineer who's blocked or uncertain should be able to escalate within
a day, not sit on it for a week hoping it resolves itself — the cost of
a false-alarm escalation is a 15-minute conversation; the cost of a real
risk sitting unescalated for two weeks is a missed program commitment
that nobody saw coming until it was already late.

## What gets escalated, and to whom

| Situation | Escalate to | Within |
|---|---|---|
| A conversion's `REQUIRES_DECISION` finding needs a business/product decision (e.g., is an extra sequence-number gap on retry acceptable?) | Product owner for that domain | 1 business day of discovery |
| A conversion depends on another in-flight conversion that's now at risk of slipping | Tech lead, for re-sequencing | Same day |
| A legacy job has no identifiable owner or documented purpose | Tech lead + engineering manager, jointly | 1 business day |
| A behavior-test comparison against Oracle reveals a difference nobody anticipated | Tech lead immediately; may pause that conversion's "in review" status until resolved | Same day, do not wait for the next status meeting |
| The monthly cadence is at risk of missing by more than 10% | Engineering manager, for stakeholder communication | As soon as it's identified as likely, not after it's certain |
| A cross-team dependency (another team owns a consuming system) is unresponsive | Engineering manager, for cross-team escalation | After 2 business days of no response, not immediately on first contact |

## What escalation is not

Escalation is not blame-assignment, and the process is explicitly framed
that way to the team — an engineer who escalates a found risk early is
doing exactly what the process asks for, not reporting a personal
failure. A team that associates escalating with looking bad will stop
escalating early, and risks will surface later and more expensively
instead.

## Escalation record-keeping

Every escalation gets a one-line entry in the risk register
(`templates/risk-register-template.md`) at the time it's raised — not
reconstructed after the fact from memory during a retro. This is the
same discipline as `resilient-order-pipeline`'s chaos-test results log or
`pr-review-agent`'s eval results log: a record that's written in the
moment is trustworthy; a record reconstructed later tends to
unconsciously smooth over exactly the details that mattered.
