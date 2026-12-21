# EXP-CZ-039 run: putting each reason before its decision nearly perfected the date specialist

Status: reported on 2026-12-21. A pilot on public data only. Label: ADVANCED (it passed the rule fixed before the run).

EXP-CZ-038 (../EXP-CZ-038/RUN.md) doubled the date specialist's score on the longest jumps, but most of its remaining
misses had one cause. Each lesson step named its decision ("hop to the next month" or "stay") before it showed the
comparison that decided it. This run changed only the order of what each lesson line says.

## The question

If every lesson line shows its reason first and its decision second, does the specialist stop guessing?

1. The training tasks are the same 500 date problems used since EXP-CZ-033. Nothing new was drawn for training, and
   Gemma was not called.
2. A solver program rewrote the lessons with three changes:
   - each step writes the comparison first, then "hop" or "stay";
   - the leap-year check for a new year comes after the step that crosses into it, not before;
   - every step back into an earlier month writes that month's length, not only for February.
   Every line was checked against a standard calendar library.
3. Three seeds were trained for four rounds each. The best of six candidates was picked on 200 fresh tasks. It was then
   tested once against the current date specialist on 400 fresh tasks, 80 per difficulty level, plus 160 more fresh
   level 5 tasks. The EXP-CZ-037 specialist ran alongside for reference. All three got the same prompts.

The rule, fixed before the run, compared the new specialist with the current one. It had to:

- solve at least 8 more of the 400 tasks, with a one-sided 95% lower bound above zero;
- lose no more than four tasks on any of levels 1 to 4;
- do better across all 240 level 5 tasks, with a lower bound above zero;
- leave the colony's answers to 800 fresh familiar tasks exactly as before.

The bar was 8, not 20 as in earlier runs, because the current specialist already scored 368 of 400. Twenty more would
have required 388.

## What happened

The run used one desktop machine (AMD Ryzen AI Max, integrated Radeon 8050S). It took 6.0 hours of a 12.5-hour ceiling
and 1.3 megajoules of processor package energy. Ten metered phases, one attempt each, no stops. It started as soon as
another job on the same machine finished.

Two outside reviewers checked the result. Each re-graded the answers and rebuilt the statistics from the raw files, and
so did the coordinator. All three recounts matched.

## Result

Selection tasks (200), correct answers by seed and round:

| Seed-round | 0-3 | 0-4 | 1-3 | 1-4 | 2-3 | 2-4 |
|---|---:|---:|---:|---:|---:|---:|
| Correct | 197 | **198** | 197 | 197 | 193 | 197 |

Every seed reached 193 or more, so the gain does not depend on a lucky seed.

Test, 400 fresh tasks, the same tasks for all three:

| Level | New specialist | Current (EXP-CZ-038) | Older (EXP-CZ-037) |
|---|---:|---:|---:|
| 1 | 80 | 78 | 80 |
| 2 | 80 | 77 | 80 |
| 3 | 80 | 79 | 80 |
| 4 | 80 | 80 | 80 |
| 5 | 78 | 46 | 29 |
| Total | 398 (99.5%) | 360 (90.0%) | 349 (87.3%) |

The extra 160 level 5 tasks: 157 for the new specialist, 98 for the current one and 45 for the older one.

- The new specialist solved 38 more of the 400 tasks than the current one. The one-sided 95% lower bound is +30 tasks.
  The rule passed on all four parts.
- Across all 240 level 5 tasks it solved 235, against 144.
- It made 5 mistakes in 560 answers. Three came from a narrow case: moving exactly 30 days forward from a month that
  has 30 days. In each, the specialist reached the right date and then lost track during the weekday step.
- It costs about the same per solved task as the current one: 1.38 seconds and 113 joules on the 400.
- The colony answered all 800 familiar tasks exactly as before. Wrong-format prompts went to the old member, and model
  loads worked in the right order.

In plain terms: the specialist had the arithmetic. It failed when the lesson asked it to decide before it had the
reason in front of it. Reordering the lines fixed that.

## What comes next

The new specialist takes the date slot, and the current one is kept as a fallback.

The date specialist is no longer the colony's weak point. On public numbers the four new specialists now solve 1,497
of 1,600 tasks, about 1.9 points behind Gemma's earlier score. The planned sealed test asks the colony to stay within 5
points. These public numbers come from different task sets, so they are a forecast, not a result.

EXP-CZ-040 is the sealed rematch against Gemma. It starts with a full rehearsal on public tasks: freshness checks,
timing, and the private storage path for sealed answers. Only after that rehearsal is ruled on will the sealed tasks
be drawn.

## What this cannot tell you

- That the colony will hold within 5 points on sealed tasks. That is the next test.
- That every date case is solved. Moving 30 days forward from a 30-day month still trips it sometimes.
- That the gain is exactly 38 tasks. The lower bound is +30.
- Sealed performance. Everything here is public data.
- Whether the method is better than another. Three seeds is a pilot.
- Other machines or wall power. Energy is the processor package counter on one machine.
