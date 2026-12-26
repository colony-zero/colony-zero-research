# EXP-CZ-042a run: the colony's own confidence can flag some of its mistakes

Status: reported on 2026-12-26. A short probe on public data only, with no training. Label: GO (it met the bar fixed
before the run).

One goal of this project is a colony that says "I don't know" instead of making things up. Before building that, we
wanted to know if the colony carries any signal about its own mistakes. The full abstention experiment was designed
first, but a second reviewer found holes in it. Both reviewers then agreed to run this cheap probe before building
anything.

## The question

Without any new training, can the current colony (routed-colony-v7, from EXP-CZ-041) tell its right answers from its
wrong ones by how sure it was of each word it wrote?

1. For every answer we recorded the probability the model gave each word it wrote, and the runner-up word.
2. Three measures were named before the run: the least sure word in the reply, the average over the reply, and the
   gap between the top two choices inside the final answer.
3. The score is AUROC within each kind of task and level: how often a wrong answer looks less sure than a right one.
   0.5 is a coin flip and 1.0 is perfect.
4. The data:
   - 1,000 answers replayed from EXP-CZ-041, and every reply came back exactly the same;
   - 1,000 fresh tasks from the ten hardest kinds of task;
   - 180 trick tasks that look normal but cannot be answered;
   - 50 harmless rewordings of normal tasks.
5. One known scoring quirk was kept out of the verdict and reported on its own: on the hardest JSON tasks, most "errors"
   are tags listed in a different order than the checker expects.

The rule, fixed before the run: GO if the best measure reached 0.70, with a lower bound of 0.62 after correcting for
trying three measures, and 0.68 on the fresh tasks alone.

## Result

| Measure | AUROC | Lower bound (corrected) | Fresh tasks only |
|---|---:|---:|---:|
| Least sure word in the reply (best) | 0.73 | 0.66 | 0.73 |
| Gap between top two choices in the answer | 0.70 | 0.62 | 0.67 |
| Average over the reply | 0.68 | 0.60 | 0.69 |

All three parts of the rule passed, so the verdict is GO. The primary set had 1,300 answers and 80 real errors.

What it means in practice:

- Setting aside the colony's least sure 15% of answers within each kind of task removes about 29% to 34% of its
  mistakes, compared with setting aside 15% at random. This is measured over all 1,920 answers outside the JSON quirk,
  including kinds of task with no errors, where the error rate is 4.2%. On the answers it keeps, that falls to about 2.8%
  to 2.9%. (The 1,300-answer set above keeps only the kinds of task that had at least one error, so its error rate is
  higher, 6.2%.)
- Asking the same question three times and checking that the answers agree works better (AUROC 0.82). But it costs three
  times as much to run.
- Recording the word probabilities made answering about 17% slower.

## What did not work as well

- Trick tasks. Confidence helps, but it misses most of them at a useful setting. At the 85% setting it would refuse only
  35% of impossible dates and empty tables, and 47% of tasks with a missing fact. A strict grammar check refuses every
  trick task, but it also refuses every harmless rewording.
- Harmless rewordings. An extra space, a trailing new line or slightly different wording sent 44 of 50 normal tasks away
  from their specialist to the general member, and only 24 of 50 were answered right. The colony's router is too strict
  about exact wording. That is now a known weakness to fix.

## The run

The run used one desktop machine (AMD Ryzen AI Max, integrated Radeon 8050S). It took 1.4 hours of a 2.5-hour ceiling
and 0.44 megajoules of processor package energy. Seven metered phases, one attempt each, no stops.

## What comes next

The full abstention experiment (EXP-CZ-042) gets redesigned on these measured numbers, with every fix the reviewers
agreed on:

- a fair comparison with Gemma when Gemma is also allowed to say "I don't know";
- trick tasks that need real work to spot;
- a separate check that the colony does not refuse answers it would have got right.

It also has to deal with the router's strict wording and with trick tasks that confidence alone does not catch.

## What this cannot tell you

- That the colony is good at knowing when it is wrong. 0.73 is a real but moderate signal.
- That it can spot impossible questions. Confidence alone missed most of them.
- How it compares with Gemma. Gemma was not run here.
- Much about rare cases. There were 80 real errors, all on public data.
