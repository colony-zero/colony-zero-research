# EXP-CZ-023 run: the colony came within 1.5 points of the 12B model and stayed about fourteen times cheaper

Status: reported on 2026-12-04. Every step ran to the end, including scoring. With a list specialist added, our colony
of small trained models solved 94.1% of 4,800 fresh sealed tasks against 95.5% for a 12-billion parameter model. That
is within the preregistered 5-point margin (NON-INFERIOR). Per solved task, the giant used about 14 times the colony's
time and package energy (FIVE-FOLD SHOWN: at least five times). The specialist solved far more sealed list tasks than the
colony it replaced (SPECIALIST GAIN SHOWN).

## The question

In Colony vs Giant v0 (../EXP-CZ-021/RUN.md) the 12B model beat our colony by 11.2 points, almost all of it on one
task family, list_transform. A pilot on public data (../EXP-CZ-022/RUN.md) trained a list specialist for Quinn and
projected that the gap would shrink to about 2 points. Colony vs Giant v1 tests that on sealed data nobody had seen.

- The colony, K1: v0's routed team (trained Quinn, Quentin and Rowan; see ../../COLONY.md), with the list specialist
  answering all five list_transform difficulty levels. The specialist is one small adapter for Quinn, trained on 1,000
  worked examples written by a hand-written list program.
- The giant, G: Gemma 4 12B, answering directly with the prompt template that did best per family on public data.
- K0, for the third test only: v0's colony on the list tasks, without the specialist.

Three preregistered tests, Holm-corrected at 0.05 overall:

1. H23.1, accuracy: is K1 no more than 5 points behind G? Tango's score test for paired proportions, one-sided, on all
   4,800 sealed tasks.
2. H23.2, cost: does K1 use at least five times less time and at least five times less package energy per solved task
   than G? A one-sided task bootstrap for each measure (10,000 resamples); the larger p-value counts.
3. H23.3, specialist: does K1 solve more sealed list tasks than K0? Exact one-sided McNemar test on the 1,200 list tasks.

Both systems answered every sealed task this time (v0's giant answered a quarter of them). Everything ran on one
desktop machine with an AMD Ryzen AI Max processor and its integrated Radeon 8050S graphics. Energy is the processor
package counter (cores plus the integrated GPU), read around every job, with model loading counted inside the job.

## What happened

1. The frozen design was anchored in Bitcoin (block 978,638). Its hash is in ../../commitments/EXP-CZ-023/.
2. The sealed test (4,800 tasks: four task families, five difficulty levels, 240 tasks per cell) was generated after
   that anchor on a separate machine with a new secret salt. None of its tasks match a task from any earlier experiment.
   Its commitment was anchored in Bitcoin (block 978,651).
3. The run kit was built from the sealed tasks, checked against the frozen design and locked.
4. The models answered from 13:31 UTC on 2026-12-04 to 00:30 UTC on 2026-12-05, about 11 hours. All 50 run units were
   valid on their first attempt. No unit failed, waited or overlapped a scheduled job.
5. The answers of all 50 units were committed and published before anything was scored, and that commitment was
   anchored in Bitcoin (block 978,825). Scoring ran only after that anchor confirmed.

No deviation from the frozen design.

## Result

| System | Tasks solved | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|
| K1, the colony with the list specialist | 4,515 of 4,800 (94.1%) | 0.42 | 37.9 |
| G, Gemma 4 12B | 4,586 of 4,800 (95.5%) | 5.79 | 559.4 |
| K0, v0's colony, list tasks only | 665 of 1,200 (55.4%) | 1.19 | 107.2 |

- H23.1, accuracy: NON-INFERIOR. The colony is 1.5 points behind the giant (95% interval 0.8 to 2.1 points behind),
  well inside the 5-point margin. Only the giant solved 163 tasks, only the colony 92. p = 8 x 10^-20.
- H23.2, cost: FIVE-FOLD SHOWN. Per solved task the giant used 13.8 times the colony's seconds and 14.8 times its
  package energy. None of 10,000 bootstrap resamples came near 5; p = 0.0001.
- H23.3, specialist: SPECIALIST GAIN SHOWN. On the 1,200 sealed list tasks the colony with the specialist solved 1,173,
  v0's colony 665. Only the specialist solved 517, only v0's routing 9. p = 4 x 10^-140.

Where the remaining gap is (descriptive):

| Family | Colony | Giant |
|---|---:|---:|
| arith_chain | 1,154 of 1,200 | 1,200 of 1,200 |
| graph_reach | 1,179 of 1,200 | 1,180 of 1,200 |
| json_extract | 1,009 of 1,200 | 1,007 of 1,200 |
| list_transform | 1,173 of 1,200 | 1,199 of 1,200 |

The 71-task gap is now spread out: 46 tasks in arith_chain, 26 in list_transform. The colony is slightly ahead on
json_extract. Both systems struggle on the hardest json_extract level.

The pilot projected a sealed gap of -2.1 points (interval -3.1 to -1.4). The sealed gap is -1.5, inside that range: the
gain measured on public data carried over to sealed data.

In plain terms: one small specialist, taught by worked examples, closed most of the colony's accuracy gap. The giant is
still slightly more accurate, but by less than our preregistered margin, and the colony gets its answers for about a
fourteenth of the time and energy per correct answer.

## The claim, in the preregistered wording

"The colony was shown to be within 5 points of the 12B model in sealed tasks solved (difference -1.5 points, lower bound
-2.14 at 97.5%). Per solved task, the colony used at least five times less time and package energy. The list
specialist solved more sealed list tasks than the colony it replaced."

Every report gives the accuracy gap next to the cost ratio. A cost ratio is never quoted without it.

## Checks

Every count, every p-value, the non-inferiority bound, the cost ratios and the Holm order were recomputed by a second
program written for this check. It reads only the run ledgers and the energy records and shares no code with the
scoring program. All matched. Every ledger's hash chain linked with no break. The second program splits each job's
energy across its tasks a simpler way, and its bootstrap also put no resample at or below 5.

## What this cannot tell you

- Self-teaching. The specialist was trained on output from a hand-written list_transform program, which is more
  supervision than the colony teaching itself. That program covers list_transform only.
- The cost of training. The chosen specialist took 3,547 seconds and 241 kilojoules to train; the pilot that chose it
  used about 14 hours of GPU-job time. Training the colony's members took about 13,000 seconds and 0.85 megajoules.
  None of this is inside the per-task cost.
- Fresh choices. The specialist targets the weakness v0 found, and its training seed was picked by a rule written after
  the pilot's results. The fresh sealed tasks guard against fitting v0's tasks; they do not undo choosing which weakness
  to fix. The four task families are unchanged.
- Equivalence. NON-INFERIOR means "no more than 5 points behind". The giant still solved more.
- Run-to-run variance. Each system ran once, with greedy decoding. The bootstrap covers the choice of tasks only.
- Wall power or another machine. The counter covers the processor package, and everything ran on one machine.
- Anything beyond these four synthetic task families, other giant protocols, or larger giants.
