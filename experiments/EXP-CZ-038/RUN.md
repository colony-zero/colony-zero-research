# EXP-CZ-038 run: showing the missing steps doubled the score on the longest date jumps

Status: reported on 2026-12-20. A pilot on public data only. Label: ADVANCED (it passed the rule fixed before the run).

EXP-CZ-037 (../EXP-CZ-037/RUN.md) fixed the date specialist's leap-year mistake but made it worse on the longest date
jumps. The reviewers traced that to two steps the lessons never wrote down. This run rewrote the lessons to show them.

## The question

If the lessons write out every step, does the date specialist get the longest jumps right without losing the rest?

1. The training tasks are the same 500 date problems used before. Nothing new was drawn for training, and Gemma was not
   called.
2. A solver program rewrote each answer. Every month hop now shows how many days are left in the month and the
   subtraction that follows. The last step writes out the day sum and the full date. The weekday is found by walking
   one day at a time. Every line was checked against a standard calendar library.
3. One reviewer step happened before the run. The first draft of the new lessons dropped two sums the old lessons had
   written out. The coordinator sent it back, and the builder restored them before anything was trained.
4. Three seeds were trained for four rounds each. The best of six candidates was picked on 200 fresh tasks. It was then
   tested once against the current date specialist on 400 fresh tasks, 80 per difficulty level, plus 160 more fresh
   level 5 tasks. The older date specialist from EXP-CZ-033 ran alongside for reference. All three got the same prompts.

The rule, fixed before the run, compared the new specialist with the current one. It had to:

- solve at least 20 more of the 400 tasks, with a one-sided 95% lower bound above zero;
- lose no more than four tasks on any of levels 1 to 4;
- do better on level 5 across all 240 level 5 tasks, with a lower bound above zero;
- leave the colony's answers to 800 fresh familiar tasks exactly as before.

## What happened

The run used one desktop machine (AMD Ryzen AI Max, integrated Radeon 8050S). It took 5.9 hours of a 12.5-hour ceiling
and 1.3 megajoules of processor package energy. Ten metered phases, one attempt each, no stops. It started as soon as
the nightly test job on the same machine finished.

Two outside reviewers checked the result. Each re-graded the answers and rebuilt the statistics from the raw files, and
so did the coordinator. All three recounts matched.

## Result

Selection tasks (200), correct answers by seed and round:

| Seed-round | 0-3 | 0-4 | 1-3 | 1-4 | 2-3 | 2-4 |
|---|---:|---:|---:|---:|---:|---:|
| Correct | **181** | 179 | 172 | 172 | 148 | 171 |

Test, 400 fresh tasks, the same tasks for all three:

| Level | New specialist | Current (EXP-CZ-037) | Older (EXP-CZ-033) |
|---|---:|---:|---:|
| 1 | 80 | 80 | 80 |
| 2 | 77 | 80 | 79 |
| 3 | 80 | 80 | 77 |
| 4 | 77 | 77 | 55 |
| 5 | 54 | 25 | 18 |
| Total | 368 (92.0%) | 342 (85.5%) | 309 (77.3%) |

The extra 160 level 5 tasks: 91 for the new specialist, 46 for the current one and 54 for the older one.

- The new specialist solved 26 more of the 400 tasks than the current one, 6.5 points. The one-sided 95% lower bound is
  +17 tasks. The rule passed on all four parts.
- Level 5 more than doubled. Across all 240 level 5 tasks it solved 145, against 71. Going forward in time it solved 64
  of 107, against 1 of 107.
- The weekday mistakes nearly vanished: 5 answers had the right date and wrong weekday, against 49.
- It lost three level 2 tasks. All three start on December 31 and move forward into the next year.
- It answers more slowly because the lessons are longer: about 1.37 seconds and 113 joules per solved task on the 400,
  against 0.89 seconds and 83 joules. It never ran out of room to answer.
- The colony answered all 800 familiar tasks exactly as before. Wrong-format prompts went to the old member, and model
  loads worked in the right order.

In plain terms: once the lessons showed every number, the specialist could follow them on long jumps too.

## What still goes wrong

The reviewers read the first wrong line in every miss. 94 of the 101 misses share one cause: the lesson asks for a
decision one line before it shows the reason.

- Each step names "hop to the next month" or "stay in this month" before it writes the comparison that decides it. The
  specialist often picks the wrong one, then writes a correct comparison that contradicts it.
- When a jump crosses into a new year, the lesson checks the new year for a leap year before the step that crosses.
  That one caused all three level 2 losses.
- Going back into February, the lesson writes February's length only for February, so the specialist sometimes skips
  it.

Only 7 of the 560 answers had a plain arithmetic or weekday slip.

## What comes next

The new specialist takes the date slot, and the current one is kept as a fallback.

The sealed rematch waits one more step. With 368 of 400 the colony would sit about 3.8 points behind Gemma on public
numbers. That is inside the 5-point margin, but the chance of showing it on sealed tasks is only about 37%. EXP-CZ-039
moves each decision after its reason and runs the same test. The sealed rematch is now EXP-CZ-040, if 039 lifts the
score to about 380.

## What this cannot tell you

- That every kind of date task is better. Level 2 lost three tasks at the year boundary.
- That the gain is at least 20 tasks. The lower bound is +17.
- That moving the decisions will fix the rest. That is the next test.
- Sealed performance. Everything here is public data.
- Whether the method is better than another. Three seeds is a pilot.
- Other machines or wall power. Energy is the processor package counter on one machine.
