# EXP-CZ-030 run: Gemma taught Quinn a second new task family, grid_walk, from 11% to 64.5%

Status: reported on 2026-12-12. A screen and a pilot on public data only. Label: ADVANCED (the grid_walk specialist
joins the colony beside the table specialist).

The previous run (../EXP-CZ-029/RUN.md) made a Gemma-taught Quinn the colony's table_agg specialist. Three more new
families from Colony vs Giant v2 were still open: date_arith, grid_walk and interval_merge. This experiment asked
whether Gemma 4 12B could write usable training answers for them, and then onboarded the most promising one.

## The question

1. A look back, with no model calls: why did the 029 child do badly on graph_reach, a yes/no family, when asked directly?
2. A screen: on 20 fresh public tasks per difficulty level, does Gemma give at least 16 usable checked answers at every
   level of each family? Usable means the checker accepts it, it is 1 to 511 tokens long, and it fits Quinn's training
   format.
3. A pilot on the family that passes most cleanly: train Quinn on 500 of Gemma's checked answers, three seeds, pick one
   version on a separate 200-task set, then test it once on 400 fresh tasks.

Two rules for the pilot, fixed before training:

1. The child solves at least 40 more of the 400 test tasks than the current colony member with the working instruction,
   with one-sided 95% lower bounds above zero against both that member and base Quinn.
2. The colony with the new specialist must route and answer 800 familiar-family tasks exactly as before, sending none of
   them to the new specialist.

Gemma was allowed as a teacher for grid_walk only, by a decision recorded after the screen and before any training answer.

## What happened

1. The look back found two things. 60 of the 029 child's 200 graph_reach answers ran into the 512-token limit before
   giving an answer, mostly on tasks where the true answer was no. When it did answer, it said yes almost every time: it
   solved 85 of 103 reachable graphs but only 4 of 97 unreachable ones.
2. The screen took 78 minutes and one pass. Two families passed.
3. The pilot took 5.7 hours of a 10-hour ceiling and 1.59 megajoules of processor package energy on one desktop
   machine (AMD Ryzen AI Max, integrated Radeon 8050S). It ran in ten metered phases, priced itself again after each one,
   and stopped for nothing. A closing check replayed the evidence without new model calls.

No deviation from the frozen plan.

## Result

The screen, usable answers out of 20 at difficulty levels 1 to 5:

| Family | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Passed |
|---|---:|---:|---:|---:|---:|---|
| grid_walk | 20 | 20 | 20 | 20 | 20 | yes |
| date_arith | 20 | 20 | 18 | 18 | 19 | yes |
| interval_merge | 20 | 20 | 20 | 15 | 15 | no |

All ten interval_merge misses ran into the 512-token limit. Every interval_merge answer that finished in time was
correct. So that family failed on answer length, not on Gemma getting the answer wrong. Our first reading said the
opposite, because the scorer labelled a cut-off answer as a wrong one; both reviewers caught it, and the ruling records
the correction. The failure stands under the rule we froze.

The grid_walk pilot, 400 fresh tasks, one greedy answer each:

| System | Solved | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|
| Gemma 4 12B | 400 (100%) | 8.92 | 822 |
| Quinn, Gemma-taught grid specialist | 258 (64.5%) | 1.46 | 127 |
| Quinn member with the instruction | 43 (10.75%) | 15.25 | 1,216 |
| Base Quinn with the instruction | 38 (9.5%) | 16.65 | 1,381 |

- Rule 1 passed: 215 more solves than the current member (lower bound +50 points) and 220 more than base Quinn (lower
  bound +51 points).
- Rule 2 passed: on 800 familiar tasks the colony with the new specialist gave the same route and the same answer as
  before on every task (758 correct), and sent none to the specialist. Three malformed grid prompts went to the old
  members as intended.
- Accuracy falls with each turn the walk contains: 100% at level 1, then 80, 66.25, 53.75 and 22.5% at level 5. On 134 of
  the 142 misses, the wrong answer is a point that some mix of left and right turns would reach. That points at turning,
  but it does not prove it.
- Per solved task the specialist is about 6 times faster than Gemma and uses about a sixth of the energy. Counting what
  onboarding cost, it pays back after about 2,800 grid_walk requests by time and 2,200 by energy, on the same machine.
- The specialist is not ready to replace a member. Asked directly about graph_reach, it solved 96 of 200 against base
  Quinn's 151, with the same pattern as the 029 child: cut-off answers and a lean toward yes.

In plain terms: the colony can now onboard a second new family from a teacher, the specialist is much cheaper than the
giant, and the router keeps the old work exactly as it was. The specialist still gets a third of the tasks wrong, mostly
on the longer walks.

## What comes next

Agreed with two reviewers: a short check of whether longer training fixes the turning errors, reusing the same 500
answers with no new teacher calls, and a read of the ten cut-off interval_merge answers. Then date_arith is onboarded
the same way, followed by a pooled comparison before the colony faces the giant again on sealed tasks.

## What this cannot tell you

- Sealed performance. Everything here is public data.
- Why the child misses turns. The left and right pattern fits, but different paths can end at the same point.
- Whether a longer answer limit would rescue interval_merge. No run tested it.
- Whether the training method is better than another. Three seeds is a pilot; a method claim needs at least five.
- Autonomy. The specialist learned from a 12B teacher, which is more supervision than the colony teaching itself.
- Other machines or wall power. Energy is the processor package counter on one machine.
