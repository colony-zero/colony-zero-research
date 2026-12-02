# EXP-CZ-021 run: the 12B model was more accurate, the colony was ten times cheaper per solved task

Status: reported on 2026-12-02. Every step needed for the three tests ran to the end, including scoring. A 12-billion
parameter model answered more sealed tasks correctly than our colony of three trained small members (GIANT AHEAD).
Per solved task, the colony used about a tenth of the time and package energy (FIVE-FOLD SHOWN: at least five times
less). The routed team solved more than its best member alone (BEATS BEST MEMBER). Two descriptive arms failed and are
reported as failed. No member is registered.

## The question

Colony vs Giant v0 asks one practical question: on the same machine, can a team of tiny trained models match a single
model about fifteen times larger than its largest member, per correct answer, in seconds and energy, and how far behind is it on accuracy?

- The colony, K: three members with one trained adapter each (Quinn, Quentin and Rowan; see ../../COLONY.md). A fixed
  router reads the task's family and difficulty from the prompt text and sends it to the member that did best on
  that cell in public practice data. The router table was chosen on public data before the freeze.
- The best member alone, B: trained Quinn on every task.
- The giant, G-direct: Gemma 4 12B, answering directly with the prompt template that did best per task family on
  public data.
- Descriptive only: Gemma with a code tool (G-tool), and the untrained three-member tool team from EXP-CZ-002b (T3).

Three preregistered tests, Holm-corrected at 0.05 overall:

1. H21.1, team: does K solve more sealed tasks than B? Exact one-sided McNemar test on all 9,600 sealed tasks.
2. H21.2, cost: does K use at least five times less time and at least five times less package energy per solved task
   than G-direct? A one-sided task bootstrap for each measure (10,000 resamples), the larger p-value counts.
3. H21.3, accuracy: do K and G-direct differ? Exact two-sided McNemar test. The giant answered the first 2,400 sealed
   tasks (120 per family-by-difficulty cell), so H21.2 and H21.3 use those.

Everything ran on one desktop machine with an AMD Ryzen AI Max processor and its integrated Radeon 8050S graphics.
Energy is the processor package counter (cores plus the integrated GPU), read around every job, with the model loading
counted inside the job.

## What happened

1. The frozen design was anchored in Bitcoin (block 978,352). Its hash is in ../../commitments/EXP-CZ-021/.
2. The sealed test (9,600 tasks across four task families at five difficulty levels) was generated after that anchor
   on a separate machine with a new secret salt, then imported and audited. Its commitment was anchored in Bitcoin
   (block 978,360).
3. The models answered from 18:12 UTC on 2026-12-01 to 07:20 UTC on 2026-12-02.
4. The answers of all 64 run units were committed and published before anything was scored, and that commitment was
   anchored in Bitcoin (block 978,449). Scoring ran only after that anchor confirmed.

One deviation, recorded before any answer was committed. The first G-tool unit failed: the tool program refused the
sealed task file because the frozen command did not pass it the sealed-task manifest. Our job queue runs units as a
strict chain, so that one deterministic failure would have blocked every later unit, including the three tests'. We
cancelled the queued entries and ran the remaining units in the frozen order with the frozen commands through the
same machine lock and job runner. Fixing the G-tool command would have changed a frozen command, so we did not. G-tool
and T3 use the same tool program; each of their eight units failed three attempts the same way and is reported as
failed. No test needs them.

56 of 64 units ran valid. The 8 failed units are exactly the G-tool and T3 units.

## Result

| System | Tasks solved | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|
| K, the routed colony | 8,090 of 9,600 (84.3%) | 0.53 | 48.5 |
| B, trained Quinn alone | 7,883 of 9,600 (82.1%) | 0.70 | 66.3 |
| G-direct, Gemma 4 12B | 2,294 of 2,400 (95.6%) | 5.68 | 551.8 |
| K on the giant's 2,400 tasks | 2,024 of 2,400 (84.3%) | | |

- H21.3, accuracy: GIANT AHEAD. On the same 2,400 tasks the giant was ahead by 11.2 percentage points (95% interval
  9.8 to 12.8). Only the giant solved 318 tasks, only the colony 48. p = 6 x 10^-50.
- H21.2, cost: FIVE-FOLD SHOWN. Per solved task the giant used 10.5 times the colony's seconds (95% lower bound 9.9)
  and 11.3 times its package energy (lower bound 10.7). None of 10,000 bootstrap resamples came near 5; p = 0.0001.
- H21.1, team: BEATS BEST MEMBER. The routed colony solved 207 more of 9,600 tasks than trained Quinn alone (2.2
  points); only K solved 371, only B 164. p = 9 x 10^-20.

Where the accuracy gap is, on the giant's 2,400 tasks (descriptive):

| Family | Colony | Giant |
|---|---:|---:|
| arith_chain | 580 of 600 | 600 of 600 |
| graph_reach | 585 of 600 | 587 of 600 |
| json_extract | 508 of 600 | 507 of 600 |
| list_transform | 351 of 600 | 600 of 600 |

List_transform holds 249 of the 270-task gap. On the other three families the colony is within 21 tasks of the giant
out of 1,800.

Also descriptive: routing by family only would have solved 8,148; a swarm rule (accept an answer two of three members
agree on) 7,797; the union of everything any member solved 8,596.

In plain terms: the giant is more accurate, almost entirely because of one task family. The colony gets its answers
for about a tenth of the time and energy per correct answer, and routing tasks between members beats the best member
working alone.

## The claim, in the preregistered wording

"The 12B model solved more sealed tasks than the colony. Per solved task, the colony used at least five times less
time and package energy. The routed team solved more than its best member alone."

Every report gives the accuracy gap next to the cost ratio. A cost ratio is never quoted without it.

## Checks

Every count, both McNemar p-values, the cost ratios and the Holm order were recomputed by a second parser written for
this check, which reads only the run ledgers and the energy records and shares no code with the scoring program. All
matched. Every ledger's hash chain linked with no break. A rerun of the cost bootstrap with another seed and a simpler
way of splitting each job's energy across its tasks also put no resample at or below 5.

## What this cannot tell you

- Run-to-run variance. Each system ran once, with greedy decoding. The bootstrap covers the choice of tasks only.
- Wall power or another machine. The counter covers the processor package, not memory, drives, fans or the power
  supply, and everything ran on one machine.
- The cost of training. Training one colony (three members) took about 13,000 seconds and 0.85 megajoules on the same
  machine, measured in a public-data pilot; it is not inside the per-task cost.
- What the giant with its code tool, or the untrained tool team, would have scored. Both failed on a missing flag in
  their frozen commands.
- Anything beyond these four synthetic task families. The colony's deficit is in one family; a test suite without it
  would read differently, and choosing such a suite after seeing this result would be post hoc.
- Whether a larger giant, another giant protocol, or a colony trained differently would change the picture.
