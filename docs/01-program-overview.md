# Program Overview

## What this program is

A program to convert legacy Oracle PL/SQL batch jobs to Java, Spring and
MongoDB. It isn't a project with one end date. New jobs keep joining the queue
as the team learns more about the old system, so the goal is a conversion rate it
can keep up.

## What "done" means for one conversion

Done means dev-and-testing-complete, and that needs all four of these:

1. **Translated.** The Java/MongoDB version exists and compiles.
2. **Flagged.** Every open question, whether the migrator's scan found it or the
   engineer did while reading the source, has an explicit decision. Until it
   does, it sits as an open item on the job's tracker row
   (`templates/conversion-tracker-template.md`) and the job isn't done.
3. **Tested against real behavior.** Unit tests at the least. Anything that
   touches money or inventory, or where "close enough" isn't good enough, is also
   compared with the original Oracle job. `docs/03-review-standards.md` says
   which jobs need that.
4. **Reviewed** by someone other than the author, against
   `docs/03-review-standards.md`. A quick approval doesn't count.

A conversion that's translated and compiles but skips 2–4 isn't "90% done". It's
not done. If we track it as anything else, we build up debt that looks like
progress on a dashboard.

Done means ready to cut over. It doesn't mean in production;
`docs/08-cutover.md` covers that part.

## The four things this process protects

When they pull against each other, this is the order:

1. **No silent behavior change.** The worst outcome in a migration like this is a
   job that looks right, compiles, passes a shallow test, and is subtly wrong
   until some edge case hits production months later. It does happen: in
   `examples/worked-conversion-record.md`, a sample job's translation ran with no
   transaction, compiled, passed the mechanical check, and was only caught by
   behavior tests.
2. **A pace we can keep.** A monthly target only means something if we're still
   meeting it six months from now. Burning the team out to hit it for one quarter
   doesn't count.
3. **Knowledge that stays when someone leaves.** Open decisions, escalations and
   onboarding steps get written down, so nothing depends on one person's memory.
4. **Honest reporting.** Stakeholders see where the program really is, including
   what's blocked and why. A dashboard that's always green isn't telling them
   anything.

## Who this is for

Tech leads and engineering managers running a migration like this, and engineers
joining one who want to understand more than "convert this file" in their first
week.
