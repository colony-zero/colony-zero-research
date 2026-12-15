# EXP-CZ-035 run: Gemma taught Quinn the fourth new family, interval_merge, from 25% to 85%

Status: reported on 2026-12-15. A pilot on public data only. Label: ADVANCED (the interval_merge specialist joins the
colony beside the table, grid and date specialists).

The previous run (../EXP-CZ-034/RUN.md) showed that Gemma 4 12B writes usable interval_merge answers at the normal
512-token limit. This run onboarded interval_merge the same way as date_arith in EXP-CZ-033 (../EXP-CZ-033/RUN.md),
with the plan fixed before any training.

An interval_merge task gives a list of number ranges and asks for them merged into the fewest ranges that cover the same
numbers.

## The question

1. Gemma writes one checked answer per fresh public practice task until each of the five difficulty levels has 100 usable
   ones (correct, under 512 tokens, and short enough for Quinn's training format), with at most 200 tries per level.
2. Base Quinn trains on those 500 answers with three seeds, four rounds each. The versions after rounds 3 and 4 compete
   on 200 separate fresh tasks, and the best one is frozen.
3. That version is tested once on 400 fresh tasks, 80 per level, against the colony member Quinn and base Quinn (both
   with the working instruction) and Gemma.

All of these had to hold, fixed before the run:

1. The child solves at least 40 more tasks than the colony member with the instruction, with a one-sided 95% lower bound
   above zero, and has a lower bound above zero against base Quinn.
2. With the interval specialist added, the colony routes and answers 800 fresh familiar-family tasks exactly as before,
   sending none of them to a specialist.
3. Twelve near-miss prompts in the wrong format go to the old member, and two rounds of ordered requests across all four
   specialists each load the right model.

Gemma's score was measured for comparison only and could not decide the result.

## What happened

The run took 15.5 hours of a 19.5-hour ceiling and 4.01 megajoules of processor package energy on one desktop machine
(AMD Ryzen AI Max, integrated Radeon 8050S). It ran in twelve metered phases, priced itself again after each one, and
stopped for nothing. A closing check replayed the evidence without new model calls. No deviation from the frozen plan.

The first start was refused before anything ran, because a nightly test job still held the machine's job queue. That
job was cancelled and the run started three minutes later, inside its allowed start window.

Gemma needed 564 tries to get 500 usable answers. The hardest level took 150 tries for its 100, mostly because answers
ran into the length limit. The selection set picked seed 0 after round 4 (179 of 200). Round 4 beat round 3 for every
seed.

## Result

interval_merge, 400 fresh tasks, the same tasks for every system:

| System | Solved | Level 4 | Level 5 | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|---:|---:|
| Gemma 4 12B | 358 (89.5%) | 87.5% | 66.25% | 27.13 | 2,524 |
| Quinn, Gemma-taught interval specialist | 340 (85.0%) | 73.75% | 72.5% | 2.95 | 222 |
| Quinn member with the instruction | 100 (25.0%) | 3.75% | 5.0% | 5.49 | 440 |
| Base Quinn with the instruction | 64 (16.0%) | 2.5% | 0% | 6.46 | 562 |

- Every check passed. Against the colony member the child gained 243 tasks and lost 3, a net 240 (lower bound +56
  points). Against base Quinn it gained a net 276 (lower bound +65).
- At level 5, the hardest, the child beat Gemma, 72.5% to 66.25%. Gemma stayed ahead at levels 1, 3 and 4.
- On 800 fresh familiar-family tasks the colony gave the same route and the same answer as before on every one (759
  correct) and sent none to a specialist. The wrong-format prompts and the ordered requests behaved as required.
- Per solved task the interval specialist is about 9 times faster than Gemma and uses about a tenth of the energy.
- Most of the child's misses at levels 4 and 5 ran into the 512-token limit: 30 of its 31 capped answers were wrong.

In plain terms: the colony now has learned specialists for all four new families, each far cheaper per solved task than
the giant, and the old work stays exactly as it was.

## What comes next

Agreed with two reviewers: a matched comparison. Four separate specialists against one Quinn adapter trained on the same
2,000 Gemma answers, with the same number of training examples, the same selection budget and fresh tasks for all four
families. It needs two full days on the machine. That answers whether splitting the work into specialists is worth it
before the colony faces the giant again on sealed tasks.

## What this cannot tell you

- Sealed performance. Everything here is public data.
- Whether the method is better than another. Three seeds is a pilot; a method claim needs at least five.
- Whether a longer answer limit would help the child on the longest problems. This run kept 512.
- Autonomy. The specialist learned from a 12B teacher, which is more supervision than the colony teaching itself.
- Other machines or wall power. Energy is the processor package counter on one machine.
