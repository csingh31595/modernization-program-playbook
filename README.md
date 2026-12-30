# Modernization Program Playbook

This is how I'd run a large migration of Oracle PL/SQL batch jobs to Java,
Spring and MongoDB, where jobs keep arriving and the team has to convert them at
a steady pace. It's a sample project, a proof of concept: a proposed process,
shown on a sample job. I wrote it down so other people can check it, use it and
argue with it.

**Contents:** [Why it exists](#why-it-exists) ·
[What it covers](#what-it-covers) · [How it works](#how-it-works) ·
[Where things are](#where-things-are) · [How to use it](#how-to-use-it) ·
[Terms](#terms)

## Why it exists

Translating a job is only part of migrating it. The worst outcome is a job that
looks right, compiles, passes a shallow test, and is quietly wrong until some
edge case hits production months later.

That happened on the sample job here. Its first translation compiled, flagged
every open decision and passed the mechanical check, but ran with no
transaction. A failure halfway would have left holds released and stock moved,
with nothing to roll back. Behavior tests caught it
([worked example](examples/worked-conversion-record.md)).

So the playbook protects four things. When they pull against each other, this is
the order:

| Priority | What it protects | What goes wrong without it |
|---|---|---|
| 1 | No silent behavior change | Wrong data or money, found late |
| 2 | A pace the team can keep | A monthly target met for one quarter, then missed |
| 3 | Knowledge that stays when someone leaves | Decisions that live in one person's memory |
| 4 | Honest reporting | A dashboard that's always green while work is blocked |

## What it covers

It's written for tech leads and engineering managers running a migration like
this, and for engineers joining one.

It answers these questions:

| Question | Short answer | Details |
|---|---|---|
| What does "done" mean? | Translated, every open question decided, tested against real behavior, and reviewed by someone else | [01](docs/01-program-overview.md) |
| What gets converted first? | Highest risk tier first, then highest business criticality | [02](docs/02-sequencing-and-prioritization.md) |
| What must pass review? | A six-point checklist, and testing matched to what the job can break | [03](docs/03-review-standards.md) |
| Who hears about problems, and how fast? | A table by situation. If you're stuck or unsure, raise it within a day | [04](docs/04-risk-escalation.md) |
| How does a new engineer get started? | A reviewed, merged conversion in the first two weeks | [05](docs/05-onboarding-new-engineers.md) |
| What gets measured and reported? | Finished conversions, open decisions and escalations, not lines of code | [06](docs/06-metrics-and-reporting.md) |
| How do we back out? | Roll back the whole cutover group, including the data written since | [07](docs/07-incident-and-rollback-playbook.md) |
| How does a job reach production? | Jobs that share data switch together, after parallel runs and sign-off | [08](docs/08-cutover.md) |

There's no code here. The code is in my other two repos (see
[How it fits with the other repos](#how-it-fits-with-the-other-repos)). This one
is about the work around the code.

## How it works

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

1. **Intake.** The migrator's scan sets a risk tier: High, Medium or Low. The
   product owner sets business criticality. Someone records whether the job
   touches money or inventory, or has an external contract.
2. **Translate.** The job is converted to Java and MongoDB. Every open question
   gets an explicit decision before the job counts as done.
3. **Test by tier.**

   | Testing tier | When it applies | What's required |
   |---|---|---|
   | 1 | Money, inventory or an external contract | Unit tests for every branch, plus comparison with real Oracle, including concurrent sessions |
   | 2 | Any finding or raised risk, with none of the above | Unit tests for every branch and flagged risk against a real MongoDB; Oracle comparison at cutover |
   | 3 | No findings, raised risks or exposure | Normal unit test coverage |

4. **Review.** Someone other than the author works through the checklist. A quick
   approval doesn't count.
5. **Cut over.** The job moves with every job and application that shares its
   data, after parallel runs (optional for Tier 3), a rehearsed rollback and
   sign-off.
6. **Bake, then decommission.** The Oracle job stays in place until the new one
   has passed its checks in production: by default 30 days for Tier 1 and 14 for
   Tiers 2 and 3.

## Where things are

| Path | What's in it |
|---|---|
| [`docs/01-program-overview.md`](docs/01-program-overview.md) | What "done" means, and the four things the process protects |
| [`docs/02-sequencing-and-prioritization.md`](docs/02-sequencing-and-prioritization.md) | Queue order, retiring jobs, dependency mapping, shared data model |
| [`docs/03-review-standards.md`](docs/03-review-standards.md) | Review checklist and testing tiers |
| [`docs/04-risk-escalation.md`](docs/04-risk-escalation.md) | Who to tell, and how fast |
| [`docs/05-onboarding-new-engineers.md`](docs/05-onboarding-new-engineers.md) | A new engineer's first two weeks |
| [`docs/06-metrics-and-reporting.md`](docs/06-metrics-and-reporting.md) | What I track, what I don't, and what stakeholders see |
| [`docs/07-incident-and-rollback-playbook.md`](docs/07-incident-and-rollback-playbook.md) | What to do when a converted job misbehaves in production |
| [`docs/08-cutover.md`](docs/08-cutover.md) | Moving the data and switching over |
| [`templates/`](templates/) | Conversion tracker, risk register, onboarding checklist, weekly status |
| [`examples/worked-conversion-record.md`](examples/worked-conversion-record.md) | The sample job `release_expired_holds` taken through the process |

### How it fits with the other repos

| Repo | Role |
|---|---|
| This one | The process and templates |
| [`oracle-to-mongo-migrator`](https://github.com/csingh31595/oracle-to-mongo-migrator) | The tool that scans and converts jobs. The sample run is in [`examples/holds-run/`](https://github.com/csingh31595/oracle-to-mongo-migrator/tree/main/examples/holds-run) |
| [`resilient-order-pipeline`](https://github.com/csingh31595/resilient-order-pipeline) | A separate service. Its postmortem format and chaos test log are the model for incident records here |

## How to use it

There's nothing to install or run to read it.

| If you are | Start with |
|---|---|
| Deciding whether this approach fits | This page, [01](docs/01-program-overview.md), then the [worked example](examples/worked-conversion-record.md) |
| Running a migration | [02](docs/02-sequencing-and-prioritization.md), [03](docs/03-review-standards.md) and [`templates/`](templates/) |
| Joining one | [05](docs/05-onboarding-new-engineers.md) and the [onboarding checklist](templates/onboarding-checklist-template.md) |
| Handling a production problem | [07](docs/07-incident-and-rollback-playbook.md) |

To adapt it, treat the numbers (deadlines, bake periods, the number of parallel
runs, the two-week onboarding goal) as starting points and set your own.

## Terms

A few of these sound alike, so here they are in one place.

| Term | Meaning |
|---|---|
| Severity | Set per finding by the migrator's scan: `REQUIRES_DECISION` or `REVIEW` |
| Risk tier | Set per job from its findings and any raised risk: High, Medium or Low. Decides queue order |
| Testing tier | Set per job from exposure, findings and raised risks: 1, 2 or 3. Decides how it's tested |
| Business criticality | Set per job by the product owner |
| Exposure | Whether a job touches money or inventory, or has an external contract |
| Cutover group | Jobs and applications that share data and switch together |
| Bake period | Time in production before the legacy job is decommissioned |
| Parallel run | Old and new jobs run on the same data and the results are compared |
