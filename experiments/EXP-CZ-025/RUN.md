# EXP-CZ-025 run: twice the self-taught rows brought the list specialist within reach of the solver-taught bar, but the chosen adapter missed it

Status: reported on 2026-12-07. Label STOP. A pilot on public data, and the follow-up EXP-CZ-024 asked for
(../EXP-CZ-024/RUN.md). The self-taught list specialist was trained again with one change fixed in advance: 2,000
checker-approved rows of its own replies instead of 1,000. On 400 fresh public test tasks it beat the 1,000-row
specialist by 3 points, and the mean of its three training seeds came within 0.2 points of R, the specialist taught by
a hand-written list program. But the frozen rule judges one adapter, chosen on a separate selection set before the
test, and that adapter was the weakest of the three on the test. Its lower bound against R was -4.25 points; the bar
was -3.00. The plan said any failed condition ends the self-taught line, so the next Colony vs Giant run keeps R.

## The question

EXP-CZ-024 found that a list specialist taught only by the checker, from its own checked answers, came within 5 points
of R. Its frozen next question was whether one change, fixed before any sampling and without selecting on the test
set, could close the rest. Before this plan was written, two independent reviews read EXP-CZ-024's ledgers. They
rejected mining hard tasks (only 27 of 400 hard practice tasks had no correct reply) and picked more rows, because the
round-2 training was short (126 steps) and its rows mixed styles.

- M1: the same sampler as EXP-CZ-024 (the round-1 self-taught specialist, seed 1) answers each of 2,000 fresh practice
  tasks 8 times; the checker keeps correct replies; each task gives up to two rows, the first correct replies by
  sample order. 2,000 rows, 400 per difficulty level, 250 training steps. Every other setting is EXP-CZ-024's, and a
  pre-run check compared the whole software kit with EXP-CZ-024's.
- Three training seeds. A 200-task selection set (S) chose each seed's epoch and the one deployment adapter, before
  the 400-task test set (E) was touched. The choices were committed to the private repository before the first test.
- References on the same E: R; EXP-CZ-024's deployment adapter (1,000 rows); the three round-1 self-taught adapters.

The frozen fork, the same conditions as EXP-CZ-024 but with no third way out:
1. The deployment adapter's paired 95% lower bound against R is at least -3.00 points.
2. The projected gap to the 12B model on the EXP-CZ-023 sealed cells, with this adapter in place of R, is at least
   -3.00 points (deployment adapter and every passing seed).
3. The conservative cost bound stays at least five times cheaper than the 12B model, in seconds and in joules.
4. The data gate passed.

All four: ADOPT, and a sealed Colony vs Giant v2 with the self-taught adapter is specified next. Any one failing:
STOP, v2 keeps R, and the self-taught list line ends. The plan stated a 30 to 40 percent chance of ADOPT.

## What happened

The run took 22 h 53 min of wall time on one machine (AMD Ryzen AI Max, Radeon 8050S), 54,908 queue seconds in total.

- Data gate: 13,408 of 16,000 sampled replies were correct, covering 1,945 of 2,000 tasks. Full branch: 2,000 rows
  from 1,488 distinct tasks.
- One retry, under the plan's rule: seed 0's first training attempt finished cleanly, but its energy record showed it
  overlapped a scheduled nightly maintenance job that was still running when training began. Overlapping work makes
  timing and energy unreliable, so the attempt was set aside and the seed's one allowed retry ran cleanly.
- Selection set (S solves of 200): seed 0 193, seed 1 188, seed 2 186. All three passed; seed 0 became the
  deployment adapter.

## Result

| E solves of 400 | Solves | Difficulty 5 (of 80) | Mean reply characters |
|---|---|---|---|
| R (solver-taught) | 385 | 70 | 86 |
| M1 at 2,000 rows, seed 0 (deployment) | 379 | 67 | 263 |
| M1 at 2,000 rows, seed 1 | 383 | 72 | 258 |
| M1 at 2,000 rows, seed 2 | 391 | 74 | 261 |
| EXP-CZ-024 deployment adapter (1,000 rows) | 367 | 68 | 247 |
| Round-1 self-taught adapters | 353, 351, 345 | 62, 59, 59 | 243, 250, 236 |

| Measure | Value | Condition |
|---|---|---|
| Deployment adapter minus R | -1.50 points, 95% interval -4.25 to +1.25 | 1: fails (bound -3.00) |
| Projected sealed gap to the 12B model | -1.88 points (seeds -1.88, -1.60, -1.15) | 2: passes |
| Cost bound, 12B model over colony | 8.53x seconds, 9.26x joules per solved task | 3: passes |
| Data gate | FULL, N = 2,000 | 4: passes |
| Seed mean minus R (robustness, not gating) | -0.17 points, interval -2.25 to +2.00 | |
| Deployment adapter minus the 1,000-row adapter | +3.00 points, interval +0.25 to +5.75 | Hypothesis 1 |

Condition 1 failed, so the label is STOP.

## The claim, in the preregistered wording

- Label: STOP. Colony vs Giant v2 keeps the solver-taught specialist R, and the self-taught list_transform line ends.
- Hypothesis 1, the 2,000-row deployment adapter beats EXP-CZ-024's 1,000-row deployment adapter on fresh E:
  SUPPORTED (+3.00, lower bound +0.25; seed mean +4.33).
- Hypothesis 2 was descriptive only. The difficulty-5 gap that defined EXP-CZ-024 (R 76, self-taught 64.3 of 80) is
  not present on this test set (R 70; M1 67, 72, 74). The deployment adapter's 21 misses fall 1, 0, 5, 2 and 13 across
  difficulties 1 to 5, and reversing a list is the operation it misses most (15 of 131 tasks that contain it). This
  run does not show what caused those misses.

## Checks

The ruling recounted the run independently from raw ledgers, without the report tool's code:
- Task coverage and disjointness: practice, selection, test and training sets are disjoint by task id and prompt,
  from each other, from the sealed v1 inventory and from EXP-CZ-024's sets.
- Data gate: the 16,000-reply ledger is complete, every training row equals, byte for byte, a checker-approved reply,
  and the row draw matches.
- Choices: every selection-set choice matches, and every adapter hash matches its pin.
- Test runs: each E task appears exactly once per test run, every energy record is valid, and the only retry is the
  one described above.
- Statistics: the stratified paired bootstrap, the projection and the cost bound match the tool exactly.

Two notes, neither affecting the result: the data stage started in the evening rather than the runbook's preferred
morning window (the calendar check cleared it), and a queue listing prints harmless warnings about old entries from
an earlier experiment.

## What this cannot tell you

- Whether the self-taught specialist is worse than R. The three seeds scored 379 to 391 against R's 385, a spread
  wider than the 1.25 points by which the deployment adapter missed the bar. The fork judges one adapter chosen before
  the test on purpose, and a near miss under that rule is still a miss. Picking seed 2 now, because it scored best on
  the test, would be selecting on the test set.
- It is public-data evidence, not a sealed result. The sealed gap is a projection from EXP-CZ-023's cells.
- Why replies stay long. The self-taught replies are about three times longer than R's and take about two and a half
  times the time per task. The cost lead still holds.
- Training cost is reported separately and is outside the per-task cost bound. The energy counter covers the processor
  package, not wall power.
