# EXP-CZ-044: the table specialist learns to refuse, and narrowly misses adoption

Status: reported on 2026-12-28. Verdict: not adopted. The colony keeps its current table specialist.

EXP-CZ-043 taught the colony's table specialist to say "IDK" when no row matches, but its ordinary answers slipped. We
traced the slip to our own lessons, which wrote every long sum as one line. The specialist had always added one step at
a time. EXP-CZ-044 retrained it from the same starting point on lessons that show each running total. Its oldest, simplest
examples were replayed exactly as before.

## The test

- Training: four saved versions, two learning speeds and two passes each. One was picked on 50 practice pairs and 1,000
  ordinary questions before any test question was seen.
- A check on trick-question kinds the lessons never covered: 25 tables where the key asked for is missing, and 25
  where a two-part filter matches nothing.
- The main test: 400 impossible tables, each with a solvable twin, and 1,500 ordinary table questions. None had been
  shown to any model before. These were the questions sealed when EXP-CZ-043 stopped.
- Adoption needed four gates, fixed in advance. It had to:
  - refuse impossible tables reliably;
  - not hurt ordinary or solvable answers;
  - add something over the current colony and over a free rule that reads the colony's working;
  - cost at most 10% more time per question.

## Result

| | Retrained specialist | Current colony |
|---|---:|---:|
| Pairs fully right (says IDK to the impossible table, answers its twin) | 351 of 400 | 0 of 400 |
| Ordinary table questions right | 1,478 of 1,500 (98.5%) | 1,446 of 1,500 (96.4%) |
| Solvable twins right | 385 of 400 | 387 of 400 |
| Solvable twins answered "IDK" | 0 | 0 |
| Seconds per ordinary question | 1.28 | 1.16 |

- Refusal carried over to trick-question kinds the lessons never covered: 21 of 25 for missing keys and 21 of 25 for
  impossible two-part filters, on the check. In the main test it was 183 of 200 and 168 of 200.
- Ordinary answers got better, not worse: 52 questions fixed and 20 broken, a gain of 2.1 points. The lessons changed
  in two ways at once (step-by-step sums and replayed old examples), so this run cannot say which change helped.
- It passed two gates (refusal, and added value over the colony and the free rule) and failed two:
  - On solvable twins it fixed 12 and broke 14. That is a net loss of 2 in 400, but the gate needed proof that any
    loss is under 1 point, and 400 pairs cannot show that.
  - It took 10.5% more time per question, just over the 10% limit, because its step-by-step working is longer.

Against Gemma 4 12B, told it may say "IDK", on a matched 100 pairs and 200 ordinary questions: the retrained specialist
got 88 pairs fully right and Gemma 2. On ordinary questions it got 196 right and Gemma 198. It was over 6 times cheaper
per right answer.

## What comes next

The gates stay as they were for this run. A fresh confirmation of this same trained specialist is being planned. It will
use new questions, enough solvable twins to measure a 1-point loss, and a look at whether shorter working can bring the
time under the limit.

## What this cannot tell you

- Whether the 2-in-400 loss on solvable twins is real. The test was too small to say.
- That the specialist understands tables in general. These are generated tables in a few fixed forms, and a check on
  the raw numbers could partly tell the impossible tables from their twins.
- Anything about the colony as a whole. Only the table route was tested.
