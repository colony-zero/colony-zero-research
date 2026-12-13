# Experiments

Status words: SPECIFIED (design written), FREEZE PENDING (design final; freeze commitment root not yet published), FROZEN (root published, sealed run not finished), RUNNING, REPORTED. Claim tags follow METHODOLOGY.md.

| ID | Season | Question | Status | Claim tag |
|---|---|---|---|---|
| EXP-CZ-001 | 0 | What can one frozen tiny model solve, objectively verified? | REPORTED 2026-10-25; sealed set revealed | Dev and sealed results MEASURED (RESULTS.md) |
| EXP-CZ-009 | 0 | Second casting: how do five new founding members compare, on a fresh sealed set? | REPORTED and REVEALED 2026-10-26; sealed set 2 retired | Dev and sealed results MEASURED (RESULTS.md) |
| EXP-CZ-010 | 0 | Does one self-taught adapter per member raise its sealed solve rate? | REPORTED and REVEALED 2026-10-26 (partial manifest); set 2 retired; published after the runs, anchored by block 973187 | Sealed results MEASURED (RESULTS.md) |
| EXP-CZ-011 | 0 | Do an outside teacher's checked answers help more than a member's own? | REPORTED and REVEALED 2026-10-26 (partial manifest); set 2 retired; published after the runs, anchored by block 973187 | Sealed results MEASURED (RESULTS.md) |
| EXP-CZ-017 | 0 | First Birth: can the colony make new members, and does the teacher matter? | REPORTED and REVEALED 2026-10-26 (partial manifest); set 3 retired; published after the runs, anchored by block 973187 | Sealed results MEASURED (RESULTS.md) |
| EXP-CZ-002 | 1 | At equal total tokens, does a small team beat one model and best-of-N? | SPECIFIED | PROPOSED |
| EXP-CZ-002b | 1 | Season 1 Council and measured elimination: does removing the least useful member, by measured contribution, keep the team as good? | REPORTED and REVEALED 2026-11-11; sets S and V retired | Sealed results MEASURED (EXP-CZ-002b/RESULTS.md) |
| EXP-CZ-003 | 2 | Does a learned router improve success per unit of compute? | SPECIFIED | PROPOSED |
| EXP-CZ-004 | 3 | Do verified skills transfer to unseen problems and across models? | PILOT BLOCKED 2026-11-14 at its preregistered competence floor; no library or sealed set built (EXP-CZ-004/PILOT.md) | Pilot counts MEASURED on public calibration data |
| EXP-CZ-005 | 3 | Does a descendant beat its predecessor? | BLOCKED 2026-11-16 during data preparation by its own data rule; no model trained (EXP-CZ-005/RUN.md) | Untested |
| EXP-CZ-005b | 3 | Successor to EXP-CZ-005: does a descendant trained on its own bare checked answers beat its parent? | BLOCKED 2026-11-20 at its preregistered power stop, before the sealed test; no sealed set built (EXP-CZ-005b/RUN.md) | Dev accuracy MEASURED on public dev; hypotheses untested |
| EXP-CZ-005c | 3 | Fresh confirmation of the 005b lead: does the fresh adapter F beat its parent, and the self-trained descendants D, on sealed tasks? | BLOCKED 2026-11-21 by a verification step's time limit (a tooling defect), before any model was evaluated; sealed set retired unused (EXP-CZ-005c/RUN.md) | Untested |
| EXP-CZ-005d | 3 | Same question as EXP-CZ-005c, with a fresh sealed set and network time limits sized from counted calls | INFRASTRUCTURE 2026-11-22 at the first model test: a timestamp check built into the evaluation program failed before any task was read; sealed set retired unused (EXP-CZ-005d/RUN.md) | Untested |
| EXP-CZ-005e | 3 | Same question as EXP-CZ-005c, with a fresh sealed set and a rebuilt evaluation program | BLOCKED 2026-11-24 by a time limit set too tight for the protected test; nothing scored; sealed and protected sets retired (EXP-CZ-005e/RUN.md) | Untested |
| EXP-CZ-005f | 3 | Same question as EXP-CZ-005c, with fresh sealed and protected sets and resized time limits | INFRASTRUCTURE 2026-11-25 after every model test finished: the step that gathers answers for scoring looked the sealed test up under the wrong name; nothing scored; sealed and protected sets retired (EXP-CZ-005f/RUN.md) | Untested |
| EXP-CZ-005g | 3 | Same question as EXP-CZ-005c, with fresh sealed and protected sets and the 005f naming fix | STAGE 3 PASS 2026-11-25 for both parents: F passed the promotion gate in 5 of 5 seeds per parent and beat D; a dev-selected confirmation (EXP-CZ-005g/RUN.md) | Sealed results MEASURED (EXP-CZ-005g/RUN.md) |
| EXP-CZ-020 | 3 | At fixed rank 32, was 005g's gain the data or the rank, and does the parent's own choice of tasks matter? | REPORTED 2026-11-29: the extra practice data helped both parents (DATA EFFECT SUPPORTED); the parent's own task choice did no better than a uniform random draw (NO DIFFERENCE DETECTED); no member registered (EXP-CZ-020/RUN.md) | Sealed results MEASURED (EXP-CZ-020/RUN.md) |
| EXP-CZ-021 | 2 | Colony vs Giant v0: on one machine, how does a routed team of three trained tiny members compare with Gemma 4 12B on accuracy, and on seconds and energy per solved task? | REPORTED 2026-12-02: the 12B model was more accurate (GIANT AHEAD, 11.2 points, almost all in one task family); per solved task the colony used about a tenth of the time and package energy (FIVE-FOLD SHOWN); the routed team beat its best member (BEATS BEST MEMBER); two descriptive arms failed (EXP-CZ-021/RUN.md) | Sealed results MEASURED (EXP-CZ-021/RUN.md) |
| EXP-CZ-022 | 2 | Pilot on public data: can a list_transform specialist for Quinn close most of v0's accuracy gap while keeping the cost lead? | REPORTED 2026-12-03: ADOPT. Taught by 1,000 worked examples (one line of working per operation), the specialist solved 97% of unseen list tasks against 58% for v0's routing; projected sealed gap -2.1 points (from -11.2), cost ratio still about 10; answer-only and self-taught versions did less well (EXP-CZ-022/RUN.md) | Pilot counts MEASURED on public data; sealed numbers PROJECTED only |
| EXP-CZ-023 | 2 | Colony vs Giant v1: with the list specialist added, is the colony within 5 points of Gemma 4 12B on fresh sealed tasks, while staying at least five times cheaper per solved task? | REPORTED 2026-12-04: yes. The colony solved 94.1% of 4,800 sealed tasks against the giant's 95.5% (NON-INFERIOR, 1.5 points behind, margin 5); per solved task the giant used about 14 times the time and package energy (FIVE-FOLD SHOWN); the specialist lifted sealed list tasks from 665 to 1,173 of 1,200 (SPECIALIST GAIN SHOWN) (EXP-CZ-023/RUN.md) | Sealed results MEASURED (EXP-CZ-023/RUN.md) |
| EXP-CZ-024 | 2 | Pilot on public data: can a list specialist taught only by the checker, from its own checked answers, match the solver-taught specialist while keeping the cost lead? | REPORTED 2026-12-06: ITERATE. A second round of self-teaching beat its self-taught parent by 5 points on 400 fresh public tasks (HYPOTHESIS 1 SUPPORTED), but stayed 5 points behind the solver-taught specialist (lower bound -7.75, needed -3.00); the projected sealed gap (-2.73) and the cost lead (8.7x) would pass. Training on the shortest correct reply cut reply length by a quarter with no accuracy loss (HYPOTHESIS 2 SUPPORTED) (EXP-CZ-024/RUN.md) | Public dev results MEASURED; sealed gap PROJECTED (EXP-CZ-024/RUN.md) |
| EXP-CZ-025 | 2 | Pilot on public data: with one change fixed in advance (2,000 self-taught rows instead of 1,000), can the checker-taught list specialist meet the solver-taught bar on fresh public tasks? | REPORTED 2026-12-07: STOP. Twice the rows beat the 1,000-row specialist by 3 points (HYPOTHESIS 1 SUPPORTED) and the three-seed mean came within 0.2 points of the solver-taught specialist, but the deployment adapter chosen on the selection set missed the bar (lower bound -4.25, needed -3.00); projected sealed gap -1.88 and cost lead 8.5x would pass. The next Colony vs Giant run keeps the solver-taught specialist (EXP-CZ-025/RUN.md) | Public dev results MEASURED; sealed gap PROJECTED (EXP-CZ-025/RUN.md) |
| EXP-CZ-026 | 2 | Colony vs Giant v2: on four new task families neither system was tuned for, does the frozen colony keep up with Gemma 4 12B, and does its cost lead hold? | REPORTED 2026-12-10: no. On OOD, K1 used its A-quinn fallback on every task (K1 on OOD is A-quinn). OOD: K1 165, G 2,292 of 2,400 (GIANT AHEAD, -88.62 points); G/K1 per solve 2.58x seconds, 2.88x joules (five-fold NOT SHOWN, with that accuracy gap); ID: K1 2,256, G 2,303 (NON-INFERIOR, -1.96 points); OOD minus ID contrast -86.67 points (DROP SHOWN, joint effect of task shift, protocol shift and routing to one member). Three Bitcoin anchors; independent recount agrees. [RUN.md](EXP-CZ-026/RUN.md) |
| EXP-CZ-027 | 2 | Probe on public data: on the four v2 families, can the colony's own members produce enough verified answers to teach themselves, and does the giant's generic working instruction help them? | REPORTED 2026-12-10: BRANCH A. With the instruction, Quinn produced verified table_agg answers at every difficulty (19/19/20/15/14 of 20) and qualified; the instruction also lifted Quinn's eight-try yield on grid_walk (0.06 to 0.41) and interval_merge (0.18 to 0.49), and base Quinn did as well as adapted Quinn. Next: a one-family table_agg onboarding pilot. [RUN.md](EXP-CZ-027/RUN.md) |
| EXP-CZ-028 | 2 | Pilot on public data: does Quinn, trained on its own checked table_agg answers, beat its untrained self by 10 points without forgetting the familiar families? | REPORTED 2026-12-11: NOT ADVANCED. Self-taught Quinn rose from 25.25% to 63.25% on 400 fresh tasks (+38.0, passed), but lost 4.63 points on the familiar families against its starting weights (failed the -3 limit; the loss was all graph_reach). Gemma-taught Quinn reached 95.75% against Gemma's 99.75% at about one ninth of the time per solve. [RUN.md](EXP-CZ-028/RUN.md) |
| EXP-CZ-029 | 2 | Qualification on public data: does the frozen Gemma-taught Quinn beat the colony's current table_agg member by 40 solves without losing ground on the familiar families? | REPORTED 2026-12-12: ADVANCED. 388 of 400 fresh table_agg tasks (97.0%) against 88 for the current member (+75.0, lower bound +71.5) and 398 for Gemma 4 12B, at about a tenth of Gemma's time and energy per solve. Familiar families +28.0 points over base Quinn, but graph_reach fell 32.5 points, so future member replacements need a per-family check. [Run note](EXP-CZ-029/RUN.md) |
| EXP-CZ-030 | 2 | Screen and pilot on public data: can Gemma 4 12B teach the colony the other new families, starting with grid_walk? | REPORTED 2026-12-12: ADVANCED. Gemma's answers passed the screen on grid_walk and date_arith; interval_merge answers ran out of length. The Gemma-taught grid specialist solved 258 of 400 fresh tasks (64.5%) against 43 for the current member, at about a sixth of Gemma's time and energy per solve, and the colony's familiar-family answers did not change. [Run note](EXP-CZ-030/RUN.md) |
| EXP-CZ-031 | 2 | One-seed diagnostic on public data: does training the grid_walk specialist four rounds instead of two fix its turning errors? | REPORTED 2026-12-13: SCHEDULE HELPS. On the same 400 fresh tasks the longer-trained version solved 363 (90.75%) against 268 (67.0%) for the current specialist, lower bound +20 points, with the biggest gains on the longest walks; a solved task costs about 1.0 second and 89 joules. The current specialist stays until a separate check passes. [Run note](EXP-CZ-031/RUN.md) |
| EXP-CZ-032 | 2 | Qualification on public data: does the frozen four-round grid specialist pass the full checks to replace the current one? | REPORTED 2026-12-13: ADVANCED. On 400 new tasks it solved 371 (92.75%) against 257 for the current specialist (lower bound +24.75 points), and the colony answered 800 new familiar tasks exactly as before. The colony swapped in the better child and kept the old one for rollback. [Run note](EXP-CZ-032/RUN.md) |
| EXP-CZ-033 | 2 | Pilot on public data: can Gemma 4 12B teach the colony date_arith with a four-round plan fixed in advance? | REPORTED 2026-12-13: ADVANCED. The Gemma-taught date specialist solved 307 of 400 fresh tasks (76.75%) against 22 for the current member (lower bound +67.75 points), at about an eighth of Gemma's time and a ninth of its energy per solve, and the colony answered 800 fresh familiar tasks exactly as before. Most harder misses are leap years, one day late. [Run note](EXP-CZ-033/RUN.md) |
| EXP-CZ-006 | 4 | Can the population produce a new testable component that beats established ones? | SPECIFIED | PROPOSED |
| EXP-CZ-007 | 5 | How much of the gap to a frozen frontier baseline closes? | SPECIFIED | PROPOSED |
| EXP-CZ-008 | 1 | Can a swarm compress into one student? | PILOT BLOCKED 2026-11-13 by its preregistered futility rule; no sealed set built (EXP-CZ-008/PILOT.md) | Pilot counts MEASURED on public dev data |

Design details for 002 to 008 are in ../ROADMAP.md. EXP-CZ-001, 009, 010, 011 and 017 have preregistration and results pages. EXP-CZ-010, 011 and 017 were published after the runs; they are externally anchored no later than Bitcoin block 973187 (2026-10-26T04:42:29Z), and their 04:30:59Z freeze time is our own record. Every adapter and child run began after the anchor; five untrained control runs began before it (../public-commitments/README.md). The results of EXP-CZ-010, 011 and 017 are within four synthetic Forge task families, tested on fresh tasks from the same generators as training. They used one training seed (010, 011) or three with seed 0 deciding (017), below the five-seed rule in ../METHODOLOGY.md, so they are preliminary on seed variance. EXP-CZ-011 compares the teacher pipeline plus its larger data volume with self-training, not teacher quality alone. Two earlier specifications of the First Birth question stopped at their data gate before any child was trained and before sealed set 3 was used; EXP-CZ-017/PREREGISTRATION.md explains why.

EXP-CZ-001 pages:

- EXP-CZ-001/PREREGISTRATION.md
- EXP-CZ-001/RESULTS_SO_FAR.md
- EXP-CZ-001/RESULTS.md
- ../public-commitments/EXP-CZ-001.md

EXP-CZ-009 pages:

- EXP-CZ-009/PREREGISTRATION.md
- EXP-CZ-009/RESULTS.md
- ../public-commitments/EXP-CZ-009.md

EXP-CZ-010 pages:

- EXP-CZ-010/PREREGISTRATION.md
- EXP-CZ-010/RESULTS.md
- ../public-commitments/EXP-CZ-010.md

EXP-CZ-011 pages:

- EXP-CZ-011/PREREGISTRATION.md
- EXP-CZ-011/RESULTS.md
- ../public-commitments/EXP-CZ-011.md

EXP-CZ-017 pages:

- EXP-CZ-017/PREREGISTRATION.md
- EXP-CZ-017/RESULTS.md
- ../public-commitments/EXP-CZ-017.md
