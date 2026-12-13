# EXP-CZ-031 run: training the grid specialist twice as long lifted it from 67% to 91% on fresh tasks

Status: reported on 2026-12-13. A one-seed diagnostic on public data only. Label: SCHEDULE HELPS (no change to the
colony yet).

The previous run (../EXP-CZ-030/RUN.md) made a Gemma-taught Quinn the colony's grid_walk specialist. It solved 64.5% of
fresh tasks and fell to 22.5% on the longest walks. Most wrong answers were points that a different mix of left and
right turns would reach. Accuracy on the selection set had still been rising when its two rounds of training ended. So
this run asked a narrow question: does the same recipe, trained for four rounds instead of two, do better?

## The question

- Same 500 Gemma answers as before, same seed, same settings. Only the number of training rounds changed, from two to
  four. No new teacher answers were drawn.
- Rounds 3 and 4 were compared on 200 fresh selection tasks. The better one was frozen.
- That version and the current specialist then answered the same 400 fresh test tasks, 80 per difficulty level.

The rule, fixed before the run: longer training helps only if the one-sided 95% lower bound on the paired accuracy
difference is above zero. Whatever the result, the current specialist stays in place. One seed cannot support a claim
about the method.

We also read the ten interval_merge answers from the 030 screen that ran out of length, with no new model calls.

## What happened

1. The run took 1.6 hours of a 2-hour ceiling and 0.37 megajoules of processor package energy on one desktop machine
   (AMD Ryzen AI Max, integrated Radeon 8050S). It ran in five metered phases, priced itself again after each one,
   and stopped for nothing. A closing check replayed the evidence without new model calls.
2. Round 4 won the selection set, 183 of 200 against 179 for round 3.

No deviation from the frozen plan.

## Result

grid_walk, 400 fresh tasks, one greedy answer each, both systems on the same tasks:

| Level | Current specialist (2 rounds) | Longer-trained (4 rounds) | Difference, points | Lower bound |
|---|---:|---:|---:|---:|
| 1 | 100% | 100% | 0 | 0 |
| 2 | 77.5% | 97.5% | +20.0 | +11.25 |
| 3 | 82.5% | 100% | +17.5 | +11.25 |
| 4 | 46.25% | 83.75% | +37.5 | +26.25 |
| 5 | 28.75% | 72.5% | +43.75 | +32.5 |
| All | 268 (67.0%) | 363 (90.75%) | +23.75 | +20.0 |

- The rule passed. The longer-trained version solved 105 tasks the current one missed and missed 10 it solved.
- Most of the gain came on the longest walks: 65 of the 95 extra solves were at levels 4 and 5.
- Errors fell from 132 to 37. Where the reply showed its working, every first mistake was a heading facing the opposite
  way after a left or right turn. The current specialist made that mistake at the very first turn in 76 of 126 such
  misses; the longer-trained one did in 3 of 25.
- No answer in either arm ran into the length limit.
- Each answer costs the same to produce, about 0.93 seconds and 81 joules. Because more of them are right, a solved
  task fell from 1.41 seconds and 122 joules to 1.02 seconds and 89 joules. Gemma's figures from the 030 run, on
  different tasks, were 8.92 seconds and 822 joules per solved task.
- The interval_merge read: 8 of the 10 cut-off answers were still working when they hit the limit, and 2 had reached
  the correct total without giving a finished answer. None was looping. So the length limit is a likely cause of that
  family's failed screen, but nothing has tested a longer one yet.

In plain terms: the grid specialist was undertrained. Two more passes over the same 500 answers fixed most of its turning
errors. Set against Gemma's figures from the 030 run, a solved task now costs about a ninth of the time and energy.

## What comes next

Agreed with two reviewers: a separate check of this exact frozen version before the colony uses it. It will face the
current specialist, the colony member and base Quinn on 400 new grid_walk tasks. The colony must also answer 800
new familiar-family tasks exactly as before. If it passes, the colony swaps in the better child for its grid specialist
and keeps the old one for rollback. Then date_arith is onboarded with four rounds fixed in advance, and interval_merge gets a
paired test of a 768-token answer limit against 512.

## What this cannot tell you

- Whether the gain repeats. This is one training seed and one test panel; the confirmation uses a fresh panel.
- Which part of the change helped. Four rounds also change the learning-rate path, so extra passes and the slower
  decay cannot be separated here.
- Whether four rounds suit other families. date_arith gets its own preregistered test.
- Sealed performance. Everything here is public data.
- Autonomy. The specialist still learned from a 12B teacher.
- Other machines or wall power. Energy is the processor package counter on one machine.
