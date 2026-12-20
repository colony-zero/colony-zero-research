# EXP-CZ-037 run: a rewritten lesson fixed the leap-year mistake and hurt the longest date jumps

Status: reported on 2026-12-20. A pilot on public data only. Label: ADVANCED (it passed the rule fixed before the run,
with one clear weakness reported below).

After EXP-CZ-036 (../EXP-CZ-036/RUN.md) the plan was to face the giant again on sealed tasks. The reviewers asked for
one repair first. The date specialist from EXP-CZ-033 (../EXP-CZ-033/RUN.md) was the weakest of the four new members,
and it kept making the same mistake: it got leap years wrong and landed one day late.

## The question

Can the date specialist learn the calendar rules if its lessons spell them out?

1. The training tasks are the same 500 date problems used in EXP-CZ-033. Nothing new was drawn for training, and Gemma
   was not called.
2. The answers changed. Before, the specialist copied Gemma's reasoning. Here a small solver program wrote each answer
   as short calendar steps. It splits the year into a century and a last pair of digits, divides to test for a leap
   year, hops month by month, and divides by seven for the weekday. Every step was checked against a standard calendar
   library.
3. Three seeds were trained for four rounds each. The best of six candidates was picked on 200 fresh tasks, then tested
   once on 400 fresh tasks against the current date specialist, 80 per difficulty level. Both got the same prompts.

The rule, fixed before the run: the new specialist must solve at least 20 more tasks, the one-sided 95% lower bound must
be above zero, and it may not lose more than four tasks on any of levels 1 to 3. The colony also had to answer 800 fresh
familiar tasks exactly as before.

## What happened

The run used one desktop machine (AMD Ryzen AI Max, integrated Radeon 8050S). It took 4.1 hours of a 12.5-hour ceiling
and 1.0 megajoule of processor package energy. Ten metered phases, one attempt each, no stops.

One change was made to the frozen plan before the run. The plan had a fixed morning start time and a nightly quiet
period. The machine is dedicated to this research, so both were removed and the run started the evening it was reviewed.
Two reviewers checked that change first. Nothing about the data, the training or the rule changed.

Two outside reviewers checked the result. Each re-graded the answers and rebuilt the statistics from the raw files, and
so did the coordinator. All three recounts matched.

## Result

Selection tasks (200), correct answers by seed and round:

| Seed-round | 0-3 | 0-4 | 1-3 | 1-4 | 2-3 | 2-4 |
|---|---:|---:|---:|---:|---:|---:|
| Correct | 170 | **173** | 173 | 172 | 168 | 172 |

Test, 400 fresh tasks, the same tasks for both:

| Level | New specialist | Current specialist |
|---|---:|---:|
| 1 | 80 | 78 |
| 2 | 80 | 78 |
| 3 | 80 | 78 |
| 4 | 79 | 52 |
| 5 | 15 | 26 |
| Total | 334 (83.5%) | 312 (78.0%) |

- The new specialist solved 22 more tasks, 5.5 points. The one-sided 95% lower bound is +10 tasks. The rule passed.
- The leap-year mistake is gone. On level 4 leap-year tasks it solved 31 of 32, against 6 of 32.
- Level 5 got worse: 15 of 80, against 26 of 80. These tasks jump 28 to 118 days across several months. Going forward
  in time it solved 2 of 44.
- The reviewers traced the level 5 misses to steps the lessons never showed. Going forward, the lesson subtracted the
  days left in the month without writing that number down, so the specialist subtracted the wrong one. The last weekday
  step was also left unexplained.
- The new specialist never ran out of room to answer. The current one did 7 times.
- It answers faster: about 0.91 seconds and 85 joules per solved task, against 1.70 seconds and 141 joules.
- The colony answered all 800 familiar tasks exactly as before. Wrong-format prompts went to the old member, and model
  loads worked in the right order.

In plain terms: writing the calendar rule out step by step fixed the mistake it was aimed at. The lessons skipped two
other steps, and the specialist did not work those out for itself.

## What comes next

The new specialist takes the date slot, and the old one is kept as a fallback. The level 5 loss is recorded with that
decision.

The sealed rematch waits one more step. On public numbers the colony would sit about 5.9 points behind Gemma with this
date score, outside the 5-point margin planned for the rematch. EXP-CZ-038 rewrites the lessons to show the missing
steps and tests level 5 on a larger set. The sealed rematch is now EXP-CZ-039.

## What this cannot tell you

- That the new specialist is better on every kind of date task. It is worse on long jumps, and a workload made mostly of
  those would favor the old one.
- That the gain is at least 20 tasks. The lower bound shows a gain above zero.
- That showing the missing steps will fix level 5. That is the next test.
- Sealed performance. Everything here is public data.
- Whether the method is better than another. Three seeds is a pilot.
- Other machines or wall power. Energy is the processor package counter on one machine.
