# EXP-CZ-029 run: the Gemma-taught Quinn qualified as the colony's table specialist, 97% at a tenth of the giant's cost

Status: reported on 2026-12-12. A qualification run on public data only. Label: ADVANCED (both rules passed).

In the previous pilot (../EXP-CZ-028/RUN.md), Quinn (0.8B) trained on 500 checked answers from Gemma 4 12B solved 95.75% of
fresh table_agg tasks, close to Gemma itself. That child had not been tested for forgetting. This run took the frozen
child, with no retraining, and asked two questions on a fresh draw: does it still beat the colony member it would
replace, and does it keep what base Quinn could already do?

## The question

- The child: base Quinn with the adapter picked in EXP-CZ-028 (Gemma-taught, Gemma-chosen prompts), frozen.
- Comparators: Quinn with its EXP-CZ-010 adapter and the "work it out first" instruction (the member that answers
  table_agg today), base Quinn with the same instruction, Gemma 4 12B, base Quinn answering directly, and the deployed
  colony (K1).

Two rules, fixed before the run:

1. On 400 fresh table_agg tasks, the child solves at least 40 more than the current member, with a one-sided 95% lower
   bound above zero.
2. On 800 fresh tasks from the four familiar families, answered directly, the child loses no more than 3 points against
   base Quinn, its starting weights (lower bound above -3).

## What happened

1. Fresh public pools were drawn and checked against every earlier exposure, including a hash-only export of the tasks
   used in the previous pilot.
2. A timing plan froze a cap for every unit: 7,439 seconds in all, under a three-hour ceiling.
3. The table tasks ran first and finished within their caps.
4. One stop. The child's familiar-family unit had been priced from a different child's timing. This child writes out
   its working on every prompt, so it runs about three times slower per task, and the timeout stopped it after 273 of
   800 answers. A reviewed amendment re-priced that one unit from its own measured speed (using only elapsed time and
   the number of answers finished), and it ran once more on all 800 tasks. No result had been looked at, and no rule or
   comparison changed. The failed attempt's time and energy are counted.
5. The rerun waited about two hours for a scheduled test job to free the machine's queue. Nothing ran in that time.
6. Everything took 6,990 seconds (1.9 hours) and 0.61 megajoules of processor package energy on one desktop machine
   (AMD Ryzen AI Max, integrated Radeon 8050S). A closing audit checked the report against the ledgers.

## Result

table_agg, 400 fresh tasks, one greedy answer each:

| System | Solved | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|
| Gemma 4 12B | 398 (99.5%) | 8.58 | 793 |
| Quinn, Gemma-taught (the child) | 388 (97.0%) | 0.88 | 75 |
| Base Quinn with the instruction | 168 (42.0%) | 2.99 | 250 |
| Current member with the instruction | 88 (22.0%) | 9.45 | 711 |

- Rule 1 passed: 300 more solves than the current member, +75.0 points (lower bound +71.5). Always giving the most common
  answer for each difficulty would solve 75.
- The 97% repeats the previous pilot's 95.75% on new tasks. By difficulty the child scored 100%, 100%, 96%, 94% and 95%.
- Against Gemma: 2.5 points lower, about 9.7 times faster and about 10.5 times less energy per solved task.
- Rule 2 passed: on the familiar families the child scored 69.6% against base Quinn's 41.6%, +28.0 points (lower bound
  +25.5).

The child is now the colony's table_agg specialist. The deployed colony keeps its existing members for the familiar
families, where it scored 93.5% on the same 800 tasks.

Break-even against Gemma, counting what training the child cost: about 1,900 tasks by time and 1,450 by energy.
Including the probe that chose this family, about 4,000 and 3,300. These assume the same machine and that every request
is a table_agg task, and they leave out this run's own cost.

## What the familiar-family number hides

Child against base Quinn, answering directly, 200 tasks per family:

| Family | Child | Base Quinn | Difference | Deployed colony |
|---|---:|---:|---:|---:|
| arith_chain | 98.5% | 14.5% | +84.0 | 97.0% |
| list_transform | 69.5% | 8.5% | +61.0 | 98.0% |
| json_extract | 66.0% | 66.5% | -0.5 | 80.0% |
| graph_reach | 44.5% | 77.0% | -32.5 | 99.0% |

The overall gain comes from two families where base Quinn, answering without working, is very weak. On graph_reach, a
yes/no question, the child fell to 44.5%, below what always answering the most common reply per difficulty would score.
The self-taught child in the previous pilot dropped on the same family. There, most lost answers were well-formed yes or
no answers with the wrong value, not broken formatting. This child's answers have not been checked that way yet.

So the forgetting rule passed, but it does not show that nothing was forgotten. That matters only if a child replaces a
whole member. As a specialist that only answers table_agg, the child never sees these families. From now on, a child
that replaces a member must pass a per-family check, not only the overall one.

## What comes next

Agreed with two reviewers:

1. Check, without running any model, how the child's graph_reach answers went wrong.
2. Measure how often Gemma produces usable checked answers on the other three new families (date_arith, grid_walk,
   interval_merge), 20 fresh tasks per difficulty, in at most two hours.
3. If grid_walk qualifies, onboard it the same way: one family, three training seeds, a test that the router sends each
   prompt to the right member, and a per-family report on the familiar tasks.
4. Before the colony faces the giant again on sealed tasks, compare the routed specialists with a single shared adapter
   trained on the same examples.

## What this cannot tell you

- Sealed performance. Everything here is public data.
- Whether the training method is reliable. This run re-tested one frozen checkpoint chosen from three training seeds.
  A claim about the method needs at least five seeds.
- Why graph_reach dropped, or why arithmetic and lists rose. The rises came with longer answers, but no test isolated
  the cause.
- Whether the colony learned on its own. The child learned from a 12B teacher outside the colony.
- Generalization to families authored later. Onboarding public families and then testing them is parity on known work,
  not transfer to new work.
- Other machines or wall power. Energy is the processor package counter on one machine.
