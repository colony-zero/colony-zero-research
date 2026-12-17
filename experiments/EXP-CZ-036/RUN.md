# EXP-CZ-036 run: one shared Quinn adapter did as well as four specialists

Status: reported on 2026-12-17. A matched comparison on public data only. Label: INCONCLUSIVE (neither side won by the
margin fixed before the run; the shared adapter scored slightly higher).

By the end of EXP-CZ-035 (../EXP-CZ-035/RUN.md) the colony had four Gemma-taught specialists, one each for the four new
families: table_agg, grid_walk, date_arith and interval_merge. This run asked whether splitting the work four ways is
worth it. The alternative is one Quinn adapter trained on all four families at once.

## The question

Both sides learned from the same 2,000 Gemma answers, 500 per family. Each got the same number of training examples
(8,000 per seed over four rounds), the same three seeds and the same way of choosing a winner.

1. The specialist side is a set of four adapters with the same seed and round. Some came from earlier runs, after checks
   that they matched the recipe. The rest were trained here.
2. The shared side is one adapter trained on all 2,000 answers mixed together.
3. Each side picked its best seed and round on 400 fresh selection tasks, 100 per family. Then both were tested once on
   the same 1,600 fresh tasks, 400 per family, 80 per difficulty level.

The rule, fixed before the run: a side wins if it leads by at least 2 points, its one-sided 95% lower bound is above
zero, and no family drops more than 5 points. Otherwise the result is inconclusive. Both sides also had to leave the
colony's answers on 800 fresh familiar tasks exactly as they were.

The trainer was left unchanged, so the shared adapter took 500 training steps against 512 for the four specialists
combined. That difference was stated before the run.

## What happened

The run needed two full days, so it ran in two booked windows on one desktop machine (AMD Ryzen AI Max, integrated
Radeon 8050S). The machine's job queue reserved both days in advance, so the nightly test job could not block the start.

The first day trained five adapters, then stopped at a sealed checkpoint. The second day checked that seal, trained the
rest and ran every test. The two days took 14.4 and 13.3 hours of 19.5-hour ceilings, and 6.06 megajoules of processor
package energy in total. Seventeen metered phases, one attempt each, no stops. No deviation from the frozen plan.

The two outside reviewers ran out of usage before they could check the result. A separate checker recounted every
number from the raw files instead. It re-graded all 3,200 test answers and rebuilt the statistics by hand. Everything
matched.

## Result

Selection tasks (400), correct answers by seed and round:

| Seed-round | 0-3 | 0-4 | 1-3 | 1-4 | 2-3 | 2-4 |
|---|---:|---:|---:|---:|---:|---:|
| Four specialists | 341 | **359** | 337 | 353 | 346 | 355 |
| One shared adapter | 357 | 363 | 360 | **369** | 353 | 363 |

Test, 1,600 fresh tasks, the same tasks for both sides:

| Family | Four specialists | One shared adapter |
|---|---:|---:|
| date_arith | 318 | 330 |
| grid_walk | 370 | 368 |
| interval_merge | 343 | 348 |
| table_agg | 386 | 383 |
| Total | 1,417 (88.6%) | 1,429 (89.3%) |

- The shared adapter solved 12 more tasks, 0.75 points. The 95% range for specialists minus shared runs from -2.4 to
  +0.9 points, so neither side met the rule.
- The specialists are at most about 1 point better on these tasks. The shared adapter scored higher at all six seed and
  round pairs on the selection tasks.
- The biggest family gap was date_arith, where the shared adapter led by 3 points. No family came near the 5-point limit.
- Both sides answered all 800 familiar tasks exactly as before. Wrong-format prompts went to the old member, and model
  loads worked in the right order.
- Training cost was about the same, about 18 hours each. Answering cost the same, about 1.54 seconds and 126 joules per
  solved task. The shared side needs one adapter instead of four.

In plain terms: splitting the new families into four specialists did not make the colony more accurate. One shared
adapter did the same job.

## What comes next

The colony keeps its current four-specialist setup for now, because this run did not test a switch. The shared adapter
is kept as a named candidate. The next step is to face the giant again on sealed tasks across all eight families. That
plan has to settle which of the two setups goes in, and it will be reviewed before anything runs.

## What this cannot tell you

- That the two setups are equal. The range rules out a large specialist advantage, but no equivalence margin was fixed
  in advance.
- Sealed performance. Everything here is public data.
- Whether this holds with more families. Four is a small number to split.
- Whether the method is better than another. Three seeds is a pilot.
- Other machines or wall power. Energy is the processor package counter on one machine.
