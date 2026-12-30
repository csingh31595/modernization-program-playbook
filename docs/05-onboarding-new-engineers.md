# Onboarding New Engineers

## Goal

A new engineer ships a reviewed, merged conversion in their first two weeks. The
work isn't trivial, so the plan gives them real support to get there. It doesn't
just hand them easy tickets.

## Before day 1

Set these up so week one isn't lost to installs: Claude Code (signed in), Python
3.11+, JDK 17+, Maven, Docker with about 7 GB free for the MongoDB and Oracle
images, and repo access. The migrator's README has the steps.

## Week 1

- **Days 1–2: read, no coding.** This playbook, plus
  `oracle-to-mongo-migrator`'s `docs/DESIGN.md` and its 5 ADRs. The aim is to
  understand why things are done this way. Then walk through
  `examples/worked-conversion-record.md` with the tech lead.
- **Days 3–5: shadow a live conversion.** Sit with an engineer working a Tier 3
  job from the standing pool, through review and merge. They drive, you ask
  questions, especially "why did the scan flag that?" and "why that identity
  strategy?"

## Week 2

- **Take your own Tier 3 job from the standing pool**
  (`docs/02-sequencing-and-prioritization.md`). It's low risk, but it gets
  the full checklist in `docs/03-review-standards.md`. The bar doesn't drop for a
  first conversion.
- **Your reviewer is named up front**, so your PR doesn't sit waiting for someone
  to pick it up.

## By the end of week 2

- The first conversion is merged, or in final review with a named blocker and
  owner.
- If anything was escalated, the new engineer has their own risk register entry.

## Two things we don't do

- **Start someone on a Tier 1 job.** It's not about ability. The Oracle
  comparison and concurrency testing take their own learning, and it's easier to
  learn the basic workflow first.
- **Skip onboarding for experienced hires.** Someone who has done migrations
  before still reads this and shadows a job. The migrator's categories and our
  review bar are specific to this work.

The day-by-day list is in `templates/onboarding-checklist-template.md`.
