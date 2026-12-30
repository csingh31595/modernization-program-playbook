# Modernization Program Playbook

This is how I'd run a large Oracle to Java/MongoDB migration of batch jobs, where
jobs keep arriving and the team has to convert them at a steady pace. It's a
proposed process, shown on a sample job. I wrote it down so other people can
check it, use it and argue with it.

There's no code here. The code is in my other two repos,
[`oracle-to-mongo-migrator`](https://github.com/csingh31595/oracle-to-mongo-migrator)
and
[`resilient-order-pipeline`](https://github.com/csingh31595/resilient-order-pipeline).
This one is about the work around the code: what gets converted first, what
"done" means, who hears about problems, and how to back out.

## A conversion's life

```mermaid
flowchart LR
    A[Intake<br/>risk, exposure, criticality] --> B[Translate]
    B --> C[Test by tier]
    C --> D[Review]
    D --> E[Dev-and-testing<br/>complete]
    E --> F[Cutover<br/>by group]
    F --> G[Bake period]
    G --> H[Legacy job<br/>decommissioned]
    F -->|problem| R[Roll back the group]
    G -->|problem| R
```

## Terms

A few of these sound alike, so here they are in one place.

| Term | Meaning |
|---|---|
| Severity | Set per finding by the migrator's scan: `REQUIRES_DECISION` or `REVIEW` |
| Risk tier | Set per job from its findings: High, Medium or Low. Decides queue order |
| Testing tier | Set per job from exposure and findings: 1, 2 or 3. Decides how it's tested |
| Business criticality | Set per job by the product owner |
| Exposure | Whether a job touches money or inventory, or has an external contract |
| Cutover group | Jobs and applications that share data and switch together |
| Bake period | Time in production before the legacy job is decommissioned |
| Parallel run | Old and new jobs run on the same data and the results are compared |

## What's in here

- [`docs/01-program-overview.md`](docs/01-program-overview.md): what "done"
  means, and the four things the process protects
- [`docs/02-sequencing-and-prioritization.md`](docs/02-sequencing-and-prioritization.md):
  what gets converted first
- [`docs/03-review-standards.md`](docs/03-review-standards.md): what a job has
  to pass in review, based on the migrator's risk categories
- [`docs/04-risk-escalation.md`](docs/04-risk-escalation.md): who to tell, and
  how fast
- [`docs/05-onboarding-new-engineers.md`](docs/05-onboarding-new-engineers.md):
  getting a new engineer to their first conversion
- [`docs/06-metrics-and-reporting.md`](docs/06-metrics-and-reporting.md): what I
  track, what I don't, and what stakeholders see
- [`docs/07-incident-and-rollback-playbook.md`](docs/07-incident-and-rollback-playbook.md):
  what to do when a converted job misbehaves in production
- [`docs/08-cutover.md`](docs/08-cutover.md): moving the data and switching over
- [`templates/`](templates/): conversion tracker, risk register, onboarding
  checklist and weekly status
- [`examples/worked-conversion-record.md`](examples/worked-conversion-record.md):
  the sample job `release_expired_holds` taken through the process after the
  fact, using
  [`examples/holds-run/`](https://github.com/csingh31595/oracle-to-mongo-migrator/tree/main/examples/holds-run)
  from the migrator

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
