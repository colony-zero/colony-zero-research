# EXP-CZ-042 run: the colony learned when to say "I don't know" about its own mistakes

Status: reported on 2026-12-27. A pilot on public data only, with no training. Label: PASS (all five gates, fixed
before the run).

One goal of this project is a colony that says "I don't know" instead of making things up. EXP-CZ-042a showed the
colony's own confidence carries a real signal about its mistakes (../EXP-CZ-042a/RUN.md). This run turned that signal
into a rule and tested it against Gemma 4 12B, a model about 15 times larger than any one colony member.

## The rule

1. The colony answers once and records how sure it was of each word.
2. If it was among its least sure answers (the bottom 18%, set on practice tasks before the test), it answers the same
   question twice more with a little randomness.
3. If neither extra answer matches the first one, it says "I don't know". Otherwise it gives its first answer.

Scoring, fixed before the run: +1 for a right answer, 0 for "I don't know", -2 for a wrong answer. A wrong answer costs
twice what a right one earns, because making things up is worse than admitting you don't know.

## The fair comparison

Gemma got the same chances:

- Gemma answering normally.
- Gemma with a confidence check fitted the same way on the same practice tasks. This is a single-pass rule: Gemma
  was not asked again.
- Gemma told plainly that it may reply "IDK" if it is unsure or the problem cannot be solved.

Both systems had the same answer length limit (1,024 tokens). Each was judged on how much saying "I don't know"
improved its own score.

## Result

1,500 fresh tasks from the ten kinds and levels where the colony makes the most mistakes:

| System | Right | Wrong | Abstained | Score |
|---|---:|---:|---:|---:|
| Colony, always answering | 1,430 | 70 | 0 | 0.860 |
| Colony with the rule | 1,429 | 47 | 24 (16 refusals, 8 cut off) | 0.890 |
| Gemma, answering normally | 1,477 | 23 | 0 | 0.954 |
| Gemma, confidence check | 1,477 | 23 | 0 | 0.954 |
| Gemma, told it may say IDK | 1,475 | 24 | 1 (cut off) | 0.951 |

- The colony abstained 24 times. 16 times its rule said "I don't know", and 8 times its answer ran past the length
  limit without giving one; both count as 0. 23 of the 24 were answers it would have got wrong. It gave up only one
  right answer.
- On 400 easier tasks it never refused, and got 399 right.
- Gemma never said "I don't know" on these tasks, in any of its three versions. Its confidence check flagged nothing, and
  when told it could reply "IDK", it never did. (The one Gemma abstention is an answer cut off at the length limit.)
- The colony stayed about 7 times cheaper than Gemma: 7.1 times less time and 7.6 times less energy per task, and 6.8
  and 7.4 times less per right answer. That includes the extra answers it asks for when unsure.

All five gates passed, with lower bounds above every bar:

1. Within each kind of task, setting aside the colony's least sure 15% of answers left 45% fewer mistakes among the
   rest than setting aside 15% at random (lower bound 34%; the bar was 20%, with a lower bound of at least 10%). The
   least sure 15% held 37 of its 70 mistakes.
2. It kept answering easy tasks (400 of 400; bar 95%) and 98.4% of hard ones (98.2% without the interval tasks; bar
   80%).
3. Its score rose by 0.030 (lower bound 0.020; bar above 0).
4. Its gain from saying "I don't know" was at least as large as Gemma's (lower bound +0.011; bar -0.020).
5. It stayed at least 5 times cheaper than Gemma (lower bound 6.6 times).

Every gate also passed with the interval-merging tasks left out, the one kind where Gemma struggled most earlier.

## What this does not show

- Gemma is still more accurate. Even after saying "I don't know", the colony made about twice as many mistakes as
  Gemma on these hardest tasks (47 against 23), and Gemma's score is higher (0.954 against 0.890). The colony passed
  the comparison because it used "I don't know" well and Gemma never used it at all.
- Impossible questions. We also asked 180 trick questions that cannot be answered. Here Gemma, told it may say IDK, was
  far better. It refused every impossible arithmetic, JSON and list task, 87% of the table tasks (26 of 30), 63% of the graph tasks
  and 37% of the date tasks. The colony's rule refused 57% of arithmetic, 27% of table (8 of 30), 23% of list and 7% of
  JSON tasks, and none of the graph or date ones. These count only real refusals. Answers cut off at the length limit
  (3 of Gemma's and 4 of the colony's, all on table tasks) do not count as spotting an impossible question. A plain grammar check refuses all of them, but only because it rejects
  anything unusual. Spotting impossible questions is the next experiment.
- A known checker quirk. On 200 of the hardest JSON tasks the colony scored 132 under the strict checker, but only 9
  answers were really wrong; the rest listed tags in a different order. Its confidence never flagged these.
- Harmless rewording still trips the router. An extra space, a tab or slightly different wording sent 35 of 40 seen and
  37 of 40 new rewordings away from their specialist. A simple clean-up step fixed 39 of 40 rewordings of the kinds it was written
  for, but only 18 of 40 rewordings of new kinds. None of 332 malformed or off-topic prompts slipped through it.
- Public data, one machine, energy from the processor package counter.

## The run

The run used one desktop machine (AMD Ryzen AI Max, integrated Radeon 8050S). It took 23.5 hours of measured work over
two reserved windows, against a 31-hour ceiling, and 8.65 megajoules of processor package energy.

It took three attempts. Both earlier attempts stopped on their own, before any test question was asked:

- A check that Gemma still answered exactly as in EXP-CZ-040 was too strict about a re-asked question.
- A maths routine that fits the confidence threshold overshot.

Both were fixed, reviewed and archived. The third attempt ran start to finish.

## What comes next

The colony now uses this rule for normal questions. The next experiment, EXP-CZ-043, is about questions that cannot be
answered, where Gemma told it may say "IDK" is clearly ahead. It will also deal with a router that tolerates harmless
wording.
