# EXP-CZ-033 run: Gemma taught Quinn a third new task family, date_arith, from 6% to 77%

Status: reported on 2026-12-13. A pilot on public data only. Label: ADVANCED (the date_arith specialist joins the colony
beside the table and grid specialists).

Two runs ago (../EXP-CZ-031/RUN.md) four rounds of training beat two on grid_walk, and the previous run
(../EXP-CZ-032/RUN.md) put that four-round grid specialist into the colony. This run onboarded the next family from
Colony vs Giant v2, date_arith, the same way, with the four-round plan fixed before any training.

A date_arith task gives a start date and its weekday, a number of days to move, and the calendar rules. The answer is a
date, or a date and a weekday, in a fixed format.

## The question

1. Gemma 4 12B writes one checked answer per fresh public practice task until each of the five difficulty levels has 100
   usable ones (correct, 1 to 511 tokens, and short enough for Quinn's training format). Gemma was allowed as a teacher
   for date_arith only, by a decision recorded before this run.
2. Base Quinn trains on those 500 answers with three seeds, four rounds each. The versions after rounds 3 and 4 compete
   on a separate set of 200 fresh tasks, and the best one is frozen.
3. That version is tested once on 400 fresh tasks, 80 per level, against the colony member Quinn and base Quinn (both
   with the working instruction) and Gemma.

All of these had to hold, fixed before the run:

1. The child solves at least 40 more tasks than the colony member with the instruction, with a one-sided 95% lower bound
   above zero, and has a lower bound above zero against base Quinn.
2. With the date specialist added, the colony routes and answers 800 fresh familiar-family tasks exactly as before,
   sending none of them to a specialist.
3. Six near-miss prompts in the wrong format go to the old members, and eight requests in a fixed order (date, grid,
   table, other members, twice) each load the right model.

Gemma's score was measured for comparison only and could not decide the result.

## What happened

The run took 10.1 hours of a 13.5-hour ceiling and 2.58 megajoules of processor package energy on one desktop machine
(AMD Ryzen AI Max, integrated Radeon 8050S). It ran in twelve metered phases, priced itself again after each one, and
stopped for nothing. Gemma needed 542 tries to get 500 usable answers. A closing check replayed the evidence without new
model calls. No deviation from the frozen plan.

The selection set picked seed 1 after round 3 (164 of 200). The six versions scored between 159 and 164, so the seeds
landed close together.

## Result

date_arith, 400 fresh tasks, the same tasks for every system:

| System | Solved | Level 4 | Level 5 | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|---:|---:|
| Gemma 4 12B | 374 (93.5%) | 87.5% | 93.75% | 13.99 | 1,278 |
| Quinn, Gemma-taught date specialist | 307 (76.75%) | 67.5% | 32.5% | 1.74 | 141 |
| Quinn member with the instruction | 22 (5.5%) | 1.25% | 0% | 31.70 | 2,488 |
| Base Quinn with the instruction | 8 (2.0%) | 0% | 0% | 64.52 | 5,340 |

- Every check passed. Against the colony member the child gained 286 tasks and lost 1, a net 285 (lower bound +67.75
  points). Against base Quinn it gained a net 299 (lower bound +71.75).
- Levels 1 to 3 were 92.5% or better. At level 3 the child beat Gemma, 92.5% to 86.25%.
- On 800 fresh familiar-family tasks the colony gave the same route and the same answer as before on every one (756
  correct) and sent none to a specialist. The wrong-format prompts and the eight ordered requests behaved as required.
- This run was also the first real load of the new grid specialist through the colony's record of which version each
  slot serves. It loaded the right file.
- Per solved task the date specialist is about 8 times faster than Gemma and uses about a ninth of the energy.
- One pattern stands out at level 4. The child got 44 of 47 tasks right in ordinary years but only 10 of 33 in leap
  years, and every leap-year miss that finished was exactly one day late. That fits a model that forgets February 29.
  It does not prove the cause.
- It is still only a date specialist. Asked directly about graph_reach, a yes/no family, it solved 34 of 200 against
  base Quinn's 151, mostly by running out of length. That is why the colony routes only date prompts to it.

In plain terms: the colony now has three learned specialists for families it could barely touch before. Each one is
much cheaper than the giant per solved task, and the old work stays exactly as it was. Gemma still wins the longest date
problems by a wide margin.

## What comes next

Agreed with two reviewers: a short test, with no training, of whether a longer answer limit (768 tokens instead of 512)
lets Gemma write usable interval_merge answers. If it does, that family gets its own onboarding decision. Then comes a
pooled comparison across the new families before the colony faces the giant again on sealed tasks. The leap-year pattern
goes on the list for a later check.

## What this cannot tell you

- Sealed performance. Everything here is public data.
- Whether the method is better than another. Three seeds is a pilot; a method claim needs at least five.
- Why the child misses leap years. The one-day-late pattern fits, but no test isolated it.
- Autonomy. The specialist learned from a 12B teacher, which is more supervision than the colony teaching itself.
- Other machines or wall power. Energy is the processor package counter on one machine.
