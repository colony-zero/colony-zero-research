# EXP-CZ-024 run: teaching itself from its own checked answers lifted the list specialist 5 points, but not to the solver-taught bar

Status: reported on 2026-12-06. Label ITERATE. A pilot on public data. Quinn's first self-taught list specialist (L1)
answered 8 times per practice task, the Forge checker kept only its own correct replies, and those replies trained a
second-round specialist. On 400 fresh public test tasks the second round solved 5 points more than L1, but stayed 5
points behind R, the specialist taught by a hand-written list program (../EXP-CZ-022/RUN.md). Training on the shortest
correct reply instead of the first gave replies about a quarter shorter with no loss in accuracy.

## The question

In EXP-CZ-023 (../EXP-CZ-023/RUN.md) the colony came within 1.5 points of a 12B model, but only because its list
specialist R was taught by a program written for that one task family. That is more help than the colony teaching
itself. This pilot asks whether a specialist taught only by the checker, with no program writing any answer or
working, can match R on fresh public tasks while keeping the cost lead.

- R: the EXP-CZ-022 solver-taught specialist (seed 2), the bar.
- L1 reference: the three EXP-CZ-022 self-taught specialists (seeds 0 to 2), the starting point.
- M1: L1 seed 1 answers each of 2,000 practice tasks 8 times; the checker keeps correct replies; each task gives up
  to two training rows, the first correct replies by sample order. 1,000 rows, 200 per difficulty level.
- M2: the same tasks and rows, but each row is the shortest correct reply.

Each arm trained three seeds. A separate 200-task selection set (S) chose the epoch, the arm and the one deployment
adapter before the test set (E) was touched. E was then used once per adapter and chose nothing. The selection and
the list of test runs were committed to the private repository before the first test run.

The frozen fork:
1. The deployment adapter's paired 95% lower bound against R is at least -3.00 points.
2. The projected gap to the 12B model on the EXP-CZ-023 sealed cells, with this adapter in place of R, is at least
   -3.00 points (deployment and every matched seed).
3. The conservative cost bound stays at least five times cheaper than the 12B model, in seconds and in joules.
4. The data gate passed.

All four: ADOPT. 1 and 4 with 2 or 3 failing: ITERATE. 1 or 4 failing: ITERATE if the self-taught arm beats the L1
reference (lower bound above 0), else STOP.

## What happened

The run took 18 h 41 min of wall time on one machine: 45,225 GPU seconds in total, of which 12,567 s went to sampling
16,000 replies. Every unit was accepted on its first attempt, with no retries and no queue overlap.

- Data gate: 13,278 of 16,000 replies were correct, covering 1,947 of 2,000 tasks. Full branch: N = 1,000 rows per
  arm. M2's training replies totalled 166,978 characters against M1's 220,300.
- Selection set (S solves of 200, three seeds): M1 192, 193, 191; M2 186, 185, 184. M1 was chosen, seed 1 as the
  deployment adapter.

## Result

| E solves of 400 | Seeds | Mean reply characters |
|---|---|---|
| R (solver-taught) | 389 | 86 |
| M1 (first correct) | 369, 369, 372 | 246 |
| M2 (shortest correct) | 376, 375, 369 | 187 |
| L1 reference | 345, 354, 351 | 242 |

| Measure | Value | Condition |
|---|---|---|
| Deployment adapter (M1 seed 1) minus R | -5.00 points, 95% interval -7.75 to -2.25 | 1: fails (bound -3.00) |
| Projected sealed gap to the 12B model | -2.73 points (seeds -2.73, -2.73, -2.54) | 2: passes |
| Cost bound, 12B model over colony | 8.74x seconds, 9.46x joules per solved task | 3: passes |
| Data gate | FULL, N = 1,000 | 4: passes |
| M1 mean minus L1 reference | +5.00 points, interval +2.83 to +7.25 | lower bound above 0 |
| M2 mean minus M1 mean | +0.83 points, interval -1.08 to +2.75 | |

Condition 1 failed and the self-taught arm beat its L1 parent, so the label is ITERATE.

## The claim, in the preregistered wording

- Label: ITERATE. Next public-data question, frozen in the plan: can a checker-filtered self-taught list specialist
  meet every failed condition above on fresh public E with one change fixed in advance, without selecting on E?
- Hypothesis 1, each self-taught arm beats the L1 reference on E: SUPPORTED for M1 and M2.
- Hypothesis 2, shortest-correct training gives shorter replies without a material E loss: SUPPORTED. Training and
  test replies were both shorter (187 against 246 characters on E), and the M2 minus M1 lower bound (-1.08) is above
  the -2.00 margin.

## Checks

The ruling recounted the run independently from raw ledgers, without the report tool's code:
- Task coverage and disjointness: S, E and the practice pool are disjoint by task id and prompt, and disjoint from
  the earlier experiments' inventory.
- Data gate: the 16,000-reply ledger is complete, and every training row equals, byte for byte, a checker-approved
  reply. The slot draw matches.
- Choices: every S-based choice matches, and every adapter hash matches its pin.
- Test runs: each E task appears exactly once per test run, every energy record is valid, and no queue job ran
  beside another.
- Statistics: the stratified paired bootstrap, the projection and the cost bound match the tool exactly.

Three wording errata in the runbook, none affecting the result: a wrong calendar date for the start, a queue check
listing old failed entries from earlier experiments, and sample numbers written 0 to 7 where the sampler numbers them
1 to 8.

## What this cannot tell you

- It is public-data evidence, not a sealed result. The sealed gap is a projection from EXP-CZ-023's cells, not a
  measurement.
- Why the gap to R remains. R's replies are short final answers (86 characters); the self-taught replies carry about
  three times more working. Style, label noise and task coverage (874 distinct tasks against R's 1,000) all differ.
- Whether M2 is the better recipe. M2 matched M1 on E at about 18% less time per task, but the selection set chose
  M1 under the frozen rule, and nothing here re-selects on the test set. A next pilot may fix M2 in advance; it would
  need fresh selection and test tasks.
- Training cost is reported separately and is outside the per-task cost bound. The energy counter covers the processor
  package, not wall power. Everything ran on one machine (AMD Ryzen AI Max, Radeon 8050S).
