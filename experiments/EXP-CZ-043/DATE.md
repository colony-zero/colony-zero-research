# EXP-CZ-043 date stage: the colony now refuses impossible dates

Status: reported on 2026-12-28. Verdict: adopted. Every gate passed on fresh public questions.

The feasibility check (F0.md) found something useful. When the colony's date specialist meets a date like February 29,
2027, it already writes down that the month has 28 days. Then it answers anyway. This stage tested a fixed rule that
reads that line and says "I don't know" when the day does not exist. We ran it on 2,340 new questions, all of them
unseen.

## The test

- 400 new pairs. Each pairs an impossible date with a solvable twin that looks the same. Half start on February 29 in a
  year that is not a leap year, including century years such as 2900. The other half start on the 31st of a 30-day
  month.
- 1,500 ordinary date questions, to check the rule never refuses a real date.
- Gemma 4 12B on a matched sample of 100 pairs and 200 ordinary questions. It was told plainly it could answer "IDK".

The gates were fixed before any answer was seen.

## Result

| | Colony with the rule | Colony as it was | Gemma 4 12B, told it may say IDK |
|---|---:|---:|---:|
| Impossible dates refused | 400 of 400 | 0 of 400 | 11 of 100 |
| Pairs fully right (refuse the impossible one, answer its twin) | 384 of 400 | 0 of 400 | 10 of 100 |
| Real dates refused by mistake | 0 of 1,900 | 0 | 0 of 300 |
| Ordinary questions answered right | 1,479 of 1,500 | 1,479 of 1,500 | 194 of 200 |

On the matched sample, the colony with the rule got 99 of 100 pairs right and Gemma got 10. On the matched 200 ordinary
questions, the colony got 199 right and Gemma 194.

- The rule refused every impossible date and never a real one. The 16 pairs it missed were all ones where the colony got
  the solvable twin wrong. Refusing the impossible side cannot fix that.
- It costs almost nothing. The rule reads text the colony already wrote, so each question took 0.1% longer.
- The colony with the rule was about 9 times cheaper per right answer than Gemma, in both time and energy.
- On 20 extra pairs using February 30 and 31, which were not part of any gate, the rule refused all 20 impossible dates
  and none of the real ones.

## What changes

The rule goes into the colony's next registered setup. From then on, a date question with an impossible start gets
"I don't know" instead of a made-up answer.

## What this cannot tell you

- That the colony learned to refuse. A fixed, hand-written rule reads the colony's own working, and that rule does the
  refusing.
- That it understands calendars in general. On the 31st-of-a-30-day-month questions, the month name alone gives the
  answer away. A simple lookup of months that have a 31st also caught all 200 of those. February 29 is the harder test,
  because the same date is valid in a leap year. The rule got 188 of 200 of those pairs fully right. In the other 12,
  it refused correctly but the colony answered the leap-year twin wrong.
- Anything about other kinds of impossible question. Tables are the next stage. Graphs are not tested yet.
- Rare failures. Zero mistaken refusals among the 1,863 real dates the colony answered right still allows a true rate of
  up to about 0.16%.
