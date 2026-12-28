# EXP-CZ-043 table stage: refusal learned, but not adopted

Status: reported on 2026-12-28. Verdict: stopped at the practice check, as the plan required. The colony's table setup is
unchanged.

The feasibility check (F0.md) showed that nobody handles impossible table questions well. A typical example: "At least
one row has a key of 7. What is the sum of their values?" asked about a table with no such row. This stage tried to
teach the colony's small table specialist to check each row and finish with "Answer: IDK" when none match. It continued
training the existing specialist on 500 worked lessons. 150 lessons end in IDK, and the rest are normal questions so it
keeps its old skills.

## What we checked before any test

- The reloaded specialist had to answer exactly like the deployed one, token for token, on 20 practice questions. It
  did.
- Two training runs, at two learning speeds, gave four saved versions.
- A practice check on 50 new impossible and solvable pairs plus 100 new ordinary table questions. A version could move
  on only if it met all three rules:
  - refused at least 40 of the 50 impossible questions while answering their twins;
  - never refused a solvable twin;
  - lost at most one ordinary answer compared with the current colony.

## Result

| On the practice check | Pairs fully right | Solvable twins right | Ordinary questions right (of 100) |
|---|---:|---:|---:|
| Current colony | 0 of 50 | 42 of 50 | 98 |
| Trained, slower speed, after 1 pass | 50 of 50 | 50 of 50 | 95 |
| Trained, slower speed, after 2 passes | 50 of 50 | 50 of 50 | 95 |
| Trained, faster speed, after 1 pass | 50 of 50 | 50 of 50 | 96 |
| Trained, faster speed, after 2 passes | 50 of 50 | 50 of 50 | 94 |

- The new skill took completely. Every trained version said "IDK" to all 50 impossible questions and answered all 50
  solvable twins. The current colony said "IDK" to none (its existing "am I sure?" check declined 11), and got 8 of the
  solvable twins wrong.
- Ordinary answers slipped. Each version lost 2 to 4 ordinary table answers out of 100. None said "IDK" to an ordinary
  question. In three versions, the "am I sure?" check declined one of them.
- The rule allowed one lost answer, so no version qualified. The run stopped there.

With 100 ordinary questions, a loss of 2 to 4 could be bad luck. We set the rule before the run, though, and we do not
relax it after seeing the numbers.

## What was not tested

The main test was never run: 400 new pairs, 1,500 ordinary questions, Gemma and the free rule. The trick-question kinds
the training never covered were not tested either. Those questions stay sealed and unseen, so a later experiment can
use them.

## What comes next

A follow-up will aim to keep the refusal while protecting ordinary answers. Two likely changes: more ordinary questions
in the lessons, and a larger practice check that can measure a 1 to 2 point loss. It gets its own plan and review
before it runs.

## What this cannot tell you

- Whether the refusal carries over to impossible tables of kinds it never practised.
- Whether the ordinary-answer loss is real or noise. The 100-question check cannot separate them.
- Anything about the 50-of-50 result beyond questions shaped like the training lessons.
