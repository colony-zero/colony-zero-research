# EXP-CZ-034 run: Gemma's interval_merge answers pass at the normal length limit after all

Status: reported on 2026-12-14. A screen on public data only, with no training. Label: BOTH LIMITS QUALIFY, KEEP 512.

In EXP-CZ-030 (../EXP-CZ-030/RUN.md) Gemma 4 12B failed the teacher screen on interval_merge. It managed only 15 usable
answers out of 20 at the two hardest levels, and every miss ran into the 512-token answer limit. This run asked whether a
longer limit, 768 tokens, would make Gemma a usable teacher for that family.

An interval_merge task gives a list of number ranges and asks for them merged into the fewest ranges that cover the same
numbers.

## The question

Gemma answered the same 100 fresh public tasks, 20 per difficulty level, twice: once with a 512-token limit and once with
768. Each answer was graded the same way. Usable means the checker accepts it, it finished before the limit, and it fits
Quinn's training format.

The rule, fixed before the run:

1. A limit qualifies if every level has at least 16 usable answers out of 20.
2. If 512 qualifies, keep 512, even if 768 also qualifies.
3. If only 768 qualifies, longer teacher answers need a separate decision. If neither qualifies, stop and decide how to
   handle the family.

## What happened

The run took 1.6 hours of a 3-hour ceiling and 0.48 megajoules of processor package energy on one desktop machine (AMD
Ryzen AI Max, integrated Radeon 8050S). It ran in four metered phases and stopped for nothing. A closing check replayed
the evidence without new model calls. No deviation from the frozen plan.

## Result

Usable answers out of 20, by level:

| Limit | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 | Total | Hit the limit |
|---|---:|---:|---:|---:|---:|---:|---:|
| 512 tokens | 20 | 20 | 18 | 17 | 16 | 91 | 8 |
| 768 tokens | 20 | 20 | 19 | 20 | 20 | 99 | 0 |

- Both limits qualify, so the colony keeps 512. The hardest level at 512 sits exactly on the line.
- The longer limit turned 8 answers usable and made none worse. Each of the 8 finished somewhere between 515 and 705
  tokens and was correct. One level-3 answer was wrong at both limits.
- So the EXP-CZ-030 failure was a near miss on that draw of tasks, not a wide gap. Gemma gets interval_merge right; at
  512 tokens it sometimes runs out of room on the longest problems.
- The longer limit cost only 37 more seconds in total and was slightly cheaper per usable answer. The rule fixed in
  advance still picks 512.

In plain terms: the last of the four new families can now be taught the same way as the other three.

## What comes next

Agreed with two reviewers: onboard interval_merge with Gemma's checked answers at the 512-token limit, three training
seeds and four rounds each, under the same checks as date_arith. Then a pooled comparison across all four new families,
before the colony faces the giant again on sealed tasks.

## What this cannot tell you

- Whether a student trained on these answers does well. This screen trained nothing.
- Whether 512 is the best limit for training. Answers to the longest problems are cut more often at 512, so practice
  leans slightly toward shorter problems.
- Sealed performance. Everything here is public data.
- Other machines or wall power. Energy is the processor package counter on one machine.
