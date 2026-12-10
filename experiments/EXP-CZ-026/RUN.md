# EXP-CZ-026 run: on four new task families the 12B model solved 95.5% and the colony 6.9%; on the familiar families the colony stayed within 2 points (K1 on OOD is A-quinn)

Status: reported on 2026-12-10. Every step ran to the end, including scoring and an independent recount.

On OOD, K1 used its A-quinn fallback on every task. K1 on OOD is A-quinn.

On 2,400 fresh sealed tasks from four task families it had never been trained or routed for, our colony solved 165 and
Gemma 4 12B solved 2,292. The giant is far ahead (GIANT AHEAD). On those tasks the giant still spent more per solved
task, but only about 2.6 times the seconds and 2.9 times the package energy, not the five times the test asked about
(NOT SHOWN), because the colony solved so few. On 2,400 fresh tasks from the four familiar families the colony stayed
within 2 points of the giant (NON-INFERIOR at the 5-point margin). The drop from familiar to new families is large and
clear (DROP SHOWN). K1 on OOD is A-quinn.

## The question

Colony vs Giant v1 (../EXP-CZ-023/RUN.md) found our colony within 1.5 points of Gemma 4 12B and about fourteen times
cheaper per solved task, on the four task families the colony was trained on. Both systems knew those task shapes.
v2 asks what happens on families neither system was tuned for.

- The colony, K1: v1's routed team, frozen (trained Quinn, Quentin and Rowan, and the list specialist R; see
  ../../COLONY.md). Its router was written for the familiar families' wording. On the new families it sends every
  prompt to Quinn, so on that half K1 is Quinn with its EXP-CZ-010 adapter, answering the raw prompt (A-quinn).
- The giant, G: Gemma 4 12B. On the familiar families it uses v1's templates. On the new families it uses one new
  family-agnostic short-working template, because its v1 fallback would have asked for JSON the new tasks do not use.
- Controls on the new families (descriptive only): Quentin and Rowan with their adapters, and base Quinn without one.

Two strata of 2,400 sealed tasks each:

- ID: the four familiar families (arith_chain, graph_reach, json_extract, list_transform), five difficulty levels,
  120 tasks per cell.
- OOD: four new families frozen for this experiment (date_arith, grid_walk, interval_merge, table_agg), five levels,
  120 tasks per cell. Two outside readers checked them before the freeze.

Three preregistered tests, Holm-corrected at 0.05 overall, plus one secondary test:

1. H1, OOD accuracy: do K1 and G solve different shares of OOD tasks? Exact two-sided McNemar test, with Tango's 95%
   interval for the paired gap.
2. H2, OOD cost: does G use at least five times K1's seconds and at least five times its package joules per solved OOD
   task? One-sided task bootstrap per measure (10,000 resamples, seed 23); the larger p-value counts.
3. H3, the drop: is the OOD gap smaller (more negative for K1) than the ID gap? Unpooled Wald contrast over the 20 cells
   of each stratum, one-sided.
4. Secondary: on ID, is K1 no more than 5 points behind G? Tango's score test, one-sided.

Everything ran on one desktop machine with an AMD Ryzen AI Max processor and its integrated Radeon 8050S graphics.
Energy is the processor package counter (cores plus the integrated GPU), read around every job, with model loading
counted inside the job.

## What happened

1. The four new families were frozen, and G passed a public format check at the limit (2 failures of 40, both in
   interval_merge). A timed public rehearsal ran every system through the real queue and set each one's speed.
2. The frozen design was anchored in Bitcoin (block 979,315). Its hash is in ../../commitments/EXP-CZ-026/.
3. The sealed test was generated after that anchor on a separate machine with a new secret salt. Candidates that
   matched any earlier source were replaced, as the design requires: 122 in ID and 4 in OOD, under the review line of
   160 per stratum. Its commitment was anchored in Bitcoin (block 979,325).
4. The run kit was built from the sealed tasks, checked against the frozen design and locked. The router fell back to
   A-quinn on all 2,400 OOD tasks, as designed; no ID task needed the fallback.
5. The models answered from 14:15 UTC on 2026-12-09 to 07:26 UTC on 2026-12-10, about 17 hours. All 48 run units were
   valid on their first attempt. No unit failed or waited.
6. The answers of all 48 units were committed and published before anything was scored, and that commitment was
   anchored in Bitcoin (block 979,525). Scoring ran only after that anchor confirmed.

Two stops, neither a change to the frozen design:

- The first generation attempt was refused by the tool's own check before anything was drawn: the default output
  folder on the secrets machine is reached through a link, and the tool refuses linked paths. The draw was rerun with
  the same tool, pointed at the real path of that same folder. The unused key file was set aside and never used.
- At the 05:30 start window the pre-run check refused twice, first because a scheduled test job was still running on
  another machine's lane, then because that lane's status file had not yet refreshed. A fresh check passed at 06:15
  local time, inside the window, and the run started. Nothing was changed.

## Result

On OOD, K1 used its A-quinn fallback on every task. K1 on OOD is A-quinn.

| Stratum | K1, the colony | G, Gemma 4 12B | Gap (K1 minus G) |
|---|---:|---:|---:|
| OOD, new families | 165 of 2,400 (6.9%) | 2,292 of 2,400 (95.5%) | -88.62 points |
| ID, familiar families | 2,256 of 2,400 (94.0%) | 2,303 of 2,400 (96.0%) | -1.96 points |

- H1, OOD accuracy: GIANT AHEAD. K1 solved 165 and G 2,292 of 2,400. The gap is -88.62 points (95% Tango interval
  -89.84 to -87.28, entirely below -5 points). Only K1 solved 2 tasks, only G 2,129. p < 10^-300 (printed as 0).
  K1 on OOD is A-quinn.
- H2, OOD cost: NOT SHOWN. Per solved OOD task, G used 2.58 times K1's seconds (14.04 against 5.44) and 2.88 times its
  package joules (1,357 against 471.5). No bootstrap resample reached 5; p = 1; 95% lower bounds 2.21 and 2.47. This
  ratio travels with the OOD accuracy gap of -88.62 points: per task G cost about 36 times as much (13.41 s against
  0.37 s), but K1 solved so few tasks that its cost per solve rose sharply. K1 on OOD is A-quinn.
- ID gap, secondary test: NON-INFERIOR. K1 solved 2,256 and G 2,303 of 2,400. The gap is -1.96 points (one-sided 95%
  lower bound -2.73, inside the 5-point margin; p = 6 x 10^-9). K1 on OOD is A-quinn.
- H3, OOD minus ID contrast: DROP SHOWN (joint effect of task shift, protocol shift and routing to one member).
  T = -86.67 points (95% interval -88.10 to -85.24). Without json_extract/5 (see below), T' = -85.16 points (95%
  interval -86.55 to -83.77). K1 on OOD is A-quinn.

Holm order H1, H3, H2: H1 rejected at 1/60, H3 rejected at 1/40, H2 not rejected at 1/20. Stopping step 3.

By family (descriptive):

| Stratum | Family | K1 | G |
|---|---|---:|---:|
| OOD | date_arith | 2 of 600 | 557 of 600 |
| OOD | grid_walk | 3 of 600 | 600 of 600 |
| OOD | interval_merge | 20 of 600 | 544 of 600 |
| OOD | table_agg | 140 of 600 | 591 of 600 |
| ID | arith_chain | 579 of 600 | 600 of 600 |
| ID | graph_reach | 590 of 600 | 596 of 600 |
| ID | json_extract | 507 of 600 | 508 of 600 |
| ID | list_transform | 580 of 600 | 599 of 600 |

OOD controls under the same raw prompts (descriptive): Quentin with its adapter 195 of 2,400, base Quinn 149, Rowan
with its adapter 21. A-quinn (K1) solved 165. Most of every small model's OOD solves are table_agg, where frequent
answers help (see below).

On ID, json_extract/5 went the other way: K1 63 of 120, G 31. json_extract/4: K1 90, G 117.

interval_merge, where G had both format failures in the public check, decides no hypothesis here: G solved 544 of 600
interval_merge tasks, and H1's gap would stay far below -5 points even if G had solved none of them.

In plain terms: on the families the colony was built for, it is still nearly as accurate as a model many times larger,
and much cheaper. On families it was never shaped for, its router has nowhere to send the prompt but one small
member, and that member solves about 7% of them, while the giant solves 95%. The colony's lead on familiar work does not
carry over to new work.

## The claim, in the preregistered wording

"On OOD, K1 used its A-quinn fallback on every task. K1 on OOD is A-quinn."

"OOD accuracy: K1 solved 165 and G 2292 of 2400; d_OOD -88.62 points (95% Tango interval -89.84 to -87.28, entirely
below -5 points); H1 GIANT AHEAD. K1 on OOD is A-quinn."

"OOD cost per solve, G over K1: seconds 2.58x, joules 2.88x; H2 NOT SHOWN (OOD accuracy gap -88.62 points). K1 on OOD
is A-quinn."

"ID gap: K1 solved 2256 and G 2303 of 2400; d_ID -1.96 points; secondary ID replication NON-INFERIOR. K1 on OOD is
A-quinn."

"OOD minus ID contrast: -86.67 points (95% interval -88.10 to -85.24); H3 DROP SHOWN (joint effect of task shift,
protocol shift and routing to one member). K1 on OOD is A-quinn."

There is no pooled headline and no overall pass or fail label. Every cost ratio is given next to its accuracy gap.

## Sealed-draw replacements beside solve rates

Replacing a candidate that matched an earlier source changes which tasks a cell asks. The design prints each cell's
replacements beside both systems' solves. Cells not listed had none.

| Cell | Replaced (of 120 positions) | K1 solved | G solved |
|---|---:|---:|---:|
| ID arith_chain/1 | 45 | 118 | 120 |
| ID list_transform/1 | 32 | 120 | 120 |
| ID json_extract/2 | 15 | 117 | 120 |
| ID json_extract/1 | 13 | 118 | 120 |
| ID graph_reach/1 | 9 | 120 | 120 |
| ID json_extract/3 | 5 | 119 | 120 |
| ID arith_chain/2 | 2 | 110 | 120 |
| ID list_transform/2 | 1 | 119 | 120 |
| OOD grid_walk/2 | 2 | 0 | 120 |
| OOD date_arith/4 | 1 | 0 | 104 |
| OOD interval_merge/3 | 1 | 3 | 111 |

Both systems solved at least 110 of 120 tasks in every replaced ID cell.

## Checks

Every count, every p-value, both intervals, the cost ratios and their bootstraps, the Holm order and every label were
recomputed by a second program written for this check without the scoring code, and reviewed by a second agent before
the run ended. It reads only the run ledgers, the energy records and the task ids. It agreed on all 64 compared
fields. Counts and labels match exactly. The two bootstrap lower bounds differ in the seventh significant digit
because the scorer adds a tiny floor to each task's cost weight; at the printed precision they are equal. A second
bootstrap with the checker's own seed and sampler gave lower bounds of 2.22 and 2.47. Every ledger's hash chain linked
with no break, and the per-task costs add back to the measured totals. Split the simpler v1 way, by all tokens, the
lower bounds are 2.26 and 2.52.

## What this cannot tell you

- K1 on OOD is exactly raw-prompt A-quinn. Its router sends every OOD prompt to Quinn, and Quinn's frozen renderer finds
  no same-family examples. G instead receives a new family-agnostic short-working template. This adaptation favors G
  and has no K1 counterpart. H3 measures the joint effect of task shift, protocol shift and routing to one member, not
  any one of them.
- Real workloads. These four synthetic families do not establish performance on unseen real work. Their arithmetic,
  tabular, interval and spatial questions may resemble material in the giant's general pretraining.
- The json_extract/5 cell. On ID the old hidden sort of tags still applies at json_extract/4 and json_extract/5, and the colony's
  examples can expose that ordering. In v1 it favored the colony at json_extract/5; here K1 again solved more there (63
  against 31). That inflates the ID gap toward K1 and pushes the contrast toward DROP SHOWN. H3' above drops that
  cell; the drop is just as clear without it.
- Other routers. The controls answer under raw prompts. Their separate results cannot show what a different router
  would achieve. Base Quinn measures only the effect of serving its EXP-CZ-010 adapter on this draw (A-quinn 165, base
  149).
- Training or self-improvement. Nothing was trained in this experiment.
- The replacement line. Under spec 0.4 the public stand-in draw counted 126 ID replacements, above that version's
  review line of 100 and halt line of 120, so generation halted for review before the freeze. No task was enqueued and
  no model saw one. Of the 126, 79 matched sources already in v1's inventory, 3 the v1 sealed inventory, 4 the task
  sets EXP-CZ-024 and 025 consumed, and 40 only the larger task pools those pilots minted, which this design names.
  Version 0.5 moved the lines, before the freeze, to review above 160 and halt above 192 per stratum. This partly
  reverses an earlier review finding that rejected about 10% replaced; 8% stays below that. No line bounds a single
  cell except running out of spares (121 per cell), which is why the replacement table above is printed.
- Sub-branch shares. Replacement shifts which kinds of task a few easy ID cells ask. On the stand-in draw, the share of
  arith_chain/1 tasks with a multiplication fell from 58.3% to 51.7% and their mean answer from 79.0 to 62.5;
  list_transform/1's "add k" share rose from 25.8% to 40.0%; graph_reach/1's "yes" share rose from 50.0% to 54.2%. Most
  of this was already present in v1's inventory. OOD is unaffected. Both systems answer the same tasks, so the shift
  changes which tasks are asked, not the pairing.
- Easy answers. Some cells reward frequent answers or shortcuts. At table_agg/1 the five-row rule makes 2 the most
  common count. At interval_merge/2 adding lengths always works. A higher difficulty label can therefore give an
  easier task. The scorer's per-cell report lists reference-only floors for reading the solve rates.
- The cost of training. R was taught by a hand-written list_transform solver on 1,000 worked examples. Its seed rule was
  written after public results were visible. The chosen seed took 3,547 seconds and 241 kilojoules to train; the pilot
  that chose it used about 14 GPU-job hours. Training the original members took about 13,000 seconds and 0.85
  megajoules. None of this is inside the per-task cost. K1's original specialist target came from earlier sealed
  evidence; a fresh draw limits item reuse but keeps that design history.
- Equivalence. NON-INFERIOR on ID means "no more than 5 points behind" at that margin. The giant still solved more. H1
  tests equality; where its interval sits relative to -5 points is descriptive.
- Wall power or another machine. The counter covers the processor package on one machine, not wall power. Grouped
  member runs include model loads and leave out live per-request router overhead. On OOD, G's eight model loads (97
  seconds) and K1's four (18 seconds) are inside H2.
- Run-to-run variance. Each system ran once, with greedy decoding. The intervals cover the choice of tasks only, given
  these fixed systems, the tasks' generating rules and this run.
