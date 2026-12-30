# Modernization Program Playbook

A process for running a large-scale Oracle-to-Java/MongoDB batch-job
migration as an ongoing program, with dev-and-testing-complete as the
delivery bar. It is written down so it's checkable and reusable rather
than living only in one person's head.

**This repo is deliberately mostly writing, not code.** The two companion
repos (`oracle-to-mongo-migrator`, `resilient-order-pipeline`) show the
technical systems; this one shows the process that makes a monthly
conversion target a sustainable, predictable cadence instead of a number
that happens to come out of chaos once a month.

## Why this exists as its own repo

A process that only lives in one person's head doesn't scale past that
person, isn't checkable by anyone else, and can't be handed to a new tech
lead taking over the program. Writing it down, with real templates and a
worked example, is the same discipline as writing an ADR instead of
making an architecture decision verbally — it's slower up front and
compounds in value immediately afterward.

## Contents

- [`docs/01-program-overview.md`](docs/01-program-overview.md) — what
  "done" means for a conversion, and the four properties the whole
  process protects
- [`docs/02-sequencing-and-prioritization.md`](docs/02-sequencing-and-prioritization.md) —
  how batch jobs get ordered, and why risk (not just size) drives the
  queue
- [`docs/03-review-standards.md`](docs/03-review-standards.md) — the
  actual review bar a converted job has to clear, built directly on
  `oracle-to-mongo-migrator`'s ambiguity-flag categories
- [`docs/04-risk-escalation.md`](docs/04-risk-escalation.md) — when and
  how a blocked or at-risk conversion gets escalated, and to whom
- [`docs/05-onboarding-new-engineers.md`](docs/05-onboarding-new-engineers.md) —
  how a new engineer gets to their first shipped conversion
- [`docs/06-metrics-and-reporting.md`](docs/06-metrics-and-reporting.md) —
  what gets tracked, what doesn't, and how it's reported upward without
  turning into vanity metrics
- [`docs/07-incident-and-rollback-playbook.md`](docs/07-incident-and-rollback-playbook.md) —
  what happens when a converted job misbehaves in production, built on
  `resilient-order-pipeline`'s postmortem format
- [`templates/`](templates/) — the actual templates used day to day:
  conversion tracker, risk register, onboarding checklist, weekly status
- [`examples/worked-conversion-record.md`](examples/worked-conversion-record.md) —
  one real conversion mapped onto this whole process after the fact,
  using the actual `release_expired_holds` migration from
  `oracle-to-mongo-migrator`'s `examples/holds-run/`

## How the three repos fit together

```mermaid
flowchart LR
    PB[This playbook<br/>process + templates] -->|governs how work moves| MIG[oracle-to-mongo-migrator<br/>the tool that does the conversion]
    PB -->|defines the review bar| MIG
    MIG -->|produces| JOBS[converted jobs in production]
    JOBS -->|surface incidents| INC[docs/07-incident-and-rollback-playbook.md]
    INC -->|same format as| PIPE[resilient-order-pipeline<br/>docs/postmortems/]
    PB -->|tracks cadence for| METRICS[docs/06-metrics-and-reporting.md]
```
