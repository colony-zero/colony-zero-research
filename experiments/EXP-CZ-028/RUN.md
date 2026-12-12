# EXP-CZ-028 run: Quinn taught itself a new task family (25% to 63%), but forgot one old one; Gemma-taught Quinn reached 96%

Status: reported on 2026-12-11. A pilot on public data only. Label: NOT ADVANCED (the forgetting check failed).

In Colony vs Giant v2 (../EXP-CZ-026/RUN.md) the colony could barely solve four new task families. The probe that
followed (../EXP-CZ-027/RUN.md) showed that Quinn (0.8B), with a short "work it out first" instruction, produces
checked answers on one of them, table_agg, often enough to learn from. This pilot asked the next question: if Quinn
trains on its own checked answers, does its single-try accuracy rise, without losing what it could already do?

## The question

- The parent: Quinn with its EXP-CZ-010 adapter, prompted with the instruction.
- The self-taught child: base Quinn trained on 500 of Quinn's own answers that a checker verified (the shortest correct
  answer out of eight tries, 100 per difficulty level).
- Two comparison children trained the same way on 500 answers from Gemma 4 12B, also checker-verified: one on the same
  prompts as the self-taught child, one on prompts chosen only by whether Gemma got them right. The giant was allowed
  as a local teacher for this pilot only, by a decision recorded before it wrote any answer.
- Frozen comparators: the deployed colony (K1), base Quinn, Quentin, and Gemma 4 12B itself.
- Each child is a table_agg specialist. On the familiar families the colony keeps its existing members.

Two rules, fixed before training:

1. On 400 fresh table_agg tasks, the self-taught child beats the parent by at least 10 points, with a one-sided 95%
   lower bound above zero.
2. On 800 fresh tasks from the four familiar families, answered directly, the child loses no more than 3 points against
   base Quinn, its own starting weights (lower bound above -3). This measures forgetting caused by the training.

Both must pass. Each child trained with three seeds; the version used was picked on a separate 200-task set before any
test answer was seen.

## What happened

1. Fresh public pools were drawn and checked against every earlier exposure: 2,000 practice, 200 selection and 400 test
   table_agg tasks, 800 familiar-family tasks and 600 tasks from the other three new families.
2. A timing rehearsal froze a cap for every phase: 25.9 hours in all, under a 36-hour ceiling.
3. Practice filled every quota. Nine fits, conversion and selection followed.
4. One stop: base Quinn's familiar-family unit had been given 71 seconds, priced from short prompts, while those tasks
   use a longer format with examples. The timeout killed it. A reviewed amendment re-priced that unit from measured
   timing, and it ran once more. No result had been looked at, and no rule or comparison changed.
5. Everything finished in 11.4 hours and 3.04 megajoules of processor package energy on one desktop machine (AMD Ryzen
   AI Max, integrated Radeon 8050S). A closing audit checked the report against the ledgers.

## Result

table_agg, 400 fresh tasks, one greedy answer each:

| System | Solved | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|
| Gemma 4 12B | 399 (99.75%) | 7.99 | 747 |
| Quinn, Gemma-taught (Gemma-chosen prompts) | 383 (95.75%) | 0.89 | 78 |
| Quinn, Gemma-taught (same prompts as self-taught) | 379 (94.75%) | 0.97 | 84 |
| Quinn, self-taught | 253 (63.25%) | | |
| Quentin with the instruction | 190 (47.5%) | 0.98 | 90 |
| Base Quinn with the instruction | 158 (39.5%) | 3.09 | 262 |
| Quinn parent with the instruction | 101 (25.25%) | 7.83 | 599 |
| The deployed colony (raw prompt) | 85 (21.25%) | 0.51 | 41 |

- Rule 1 passed: the self-taught child beat its parent by 38.0 points (lower bound 33.75).
- Rule 2 failed: on the familiar families the self-taught child scored 4.63 points below base Quinn (lower bound -6.63).
  The loss was all in one family. On graph_reach, a yes/no question, it fell from 74.5% to 48.5%, about coin-flip
  level. On the other three familiar families it gained slightly (arith_chain +4.5, json_extract +2.5, list_transform
  +0.5 points). A plausible cause is that training only on number answers disturbed its yes/no answers; we have not
  shown that yet.
- Because the child only answers table_agg, the deployed colony's familiar-family accuracy stays 93.25%. But the rule
  measured forgetting on purpose, so the self-taught child does not advance.
- The self-taught child's hardest level stayed weak: 31.25% at difficulty 5, against 90% for the Gemma-taught child on
  the same prompts.
- The instruction alone, without training, barely helps single answers on the other new families (date_arith 0% to
  4.5%).

Break-even against Gemma, counting what onboarding cost: the self-taught child pays back after about 4,400 tasks by time
and 3,600 by energy; the Gemma-taught child (Gemma-chosen prompts) after about 2,000 and 1,600. Including the probe that
chose this family, about 8,000 and 6,800 for the self-taught child. These assume the same machine and that every
request is a table_agg task.

In plain terms: the colony can teach itself a new kind of task from its own checked answers, and a lot of the gain came
from one round. A bigger model on the same desk is a much better teacher: its student comes within 4 points of it and
answers about nine times faster for about a tenth of the energy. Neither specialist has passed the forgetting check yet;
the Gemma-taught one has not been measured on it.

## What comes next

Agreed with two reviewers: a short check of the Gemma-taught specialist on a fresh draw, under the same two rules,
without retraining. If it passes, the colony onboards the other three new families the same way, then faces the giant
again on sealed tasks.

## What this cannot tell you

- Sealed performance. Everything here is public data. A sealed comparison comes later.
- Self-teaching on the other families. On three of the four, Quinn's own checked answers are too rare to learn from.
- Why graph_reach dropped. The pattern fits an answer-format effect, but no test isolated it.
- Whether the Gemma-taught children forget. They were not measured on the familiar families in this run.
- Autonomy. The Gemma-taught children learned from a 12B teacher, which is more supervision than the colony teaching
  itself.
- Run-to-run variance beyond three training seeds, other machines, or wall power. Energy is the processor package
  counter on one machine.
