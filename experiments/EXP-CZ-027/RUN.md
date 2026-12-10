# EXP-CZ-027 run: one generic "show your working" line let our small models start solving the families that beat them

Status: reported on 2026-12-10. A probe on public data only. Label: BRANCH A (one family qualifies for self-teaching).

In Colony vs Giant v2 (../EXP-CZ-026/RUN.md) our colony solved 165 of 2,400 sealed tasks from four new task families,
against 2,292 for Gemma 4 12B. Before training anything, we asked a cheaper question: if each small member gets eight
tries per task, how often can it produce a verified answer at all? That decides whether the colony can teach itself
from its own checked answers. We also tested the one thing the giant had that our members did not: a short, generic
instruction to work the problem out before answering.

The answer: with that instruction, Quinn (0.8B) produced verified table_agg answers at every difficulty, enough to
qualify under the rule we froze before the run. The same instruction lifted Quinn from almost nothing to usable yield
on grid_walk and interval_merge. Without it, the members stay near zero on three of the four families.

## The question

- Members: Quinn, Quentin and Rowan as they served in v2 (each with its EXP-CZ-010 adapter), plus base Quinn without an
  adapter as a control. Base Quinn could not qualify.
- Tasks: 400 fresh public tasks from the four v2 families (date_arith, grid_walk, interval_merge, table_agg), 20 per
  family and difficulty level. They were registered as used and will never appear in later training, selection or
  tests.
- Two renderings of every prompt: the raw prompt (how v2's colony saw it) and the raw prompt plus the exact working
  instruction v2's giant received.
- Eight sampled answers per member, prompt and rendering (temperature 0.7, seeds 1 to 8, up to 512 new tokens):
  25,600 answers in all. A pinned checker graded them afterwards.

The rule, frozen before the run: a member, family and rendering qualifies only if it gets at least 8 of 20 distinct
prompts right in every difficulty, and beats a shuffled baseline by at least 10 points on the three hardest levels. The
shuffled baseline grades each prompt's answers against other prompts' references, so a model that only repeats common
answers gets no credit.

## What happened

1. A timing shard measured every member on one prompt per cell. The projection fit the six-hour cap with all four
   members, so the full run was admitted.
2. The run took 15,927 seconds (4.4 hours) and 1.32 megajoules of processor package energy on one desktop machine
   (AMD Ryzen AI Max, integrated Radeon 8050S). All 25,600 answers were recorded.
3. A second check recounted the shuffled baseline and the qualifying choice independently. It matched.

No deviation from the frozen plan.

## Result

Exactly one combination qualified: Quinn, table_agg, with the working instruction. It got 19, 19, 20, 15 and 14 of 20
distinct prompts right across difficulties 1 to 5, and beat the shuffled baseline by 69 points on the three hardest
levels. Quentin on table_agg with the instruction also met the rule but ranked second (its weakest level had 12).

Share of prompts with at least one verified answer in eight tries (eight-try yield), raw prompt and with the instruction:

| Member | date_arith | grid_walk | interval_merge | table_agg |
|---|---|---|---|---|
| Quinn (adapted) | 0.02 to 0.19 | 0.06 to 0.41 | 0.18 to 0.49 | 0.51 to 0.87 |
| Quentin (adapted) | 0.32 to 0.33 | 0.00 to 0.03 | 0.22 to 0.29 | 0.61 to 0.81 |
| Rowan (adapted) | 0.00 to 0.00 | 0.00 to 0.00 | 0.06 to 0.05 | 0.12 to 0.12 |

- The instruction is what changed. Base Quinn with the instruction did as well as adapted Quinn (table_agg 0.90,
  interval_merge 0.45, grid_walk 0.40, date_arith 0.10, on the same 400 prompts). The old adapter adds little on these
  families.
- Hard levels stay hard. Even Quinn with the instruction reached only 2 and 1 distinct grid_walk prompts at
  difficulties 4 and 5, and 2 and 4 at interval_merge 4 and 5. That is why only table_agg qualified.
- Rowan barely solves any of the four families, with or without the instruction.

A first look at honesty (descriptive, on table_agg with the instruction): when all three members had to agree by
majority, they answered 28% of prompts and were wrong on 18% of those. Single members voting with themselves answered
more and were wrong more often: Quinn 37% and 24%, Quentin 66% and 38%, Rowan 7% and every answer wrong. Agreement
across different members was the most cautious signal here.

In plain terms: the colony was not as helpless on new work as v2 made it look. Part of v2's gap was how the question was
asked. With one generic line, Quinn can produce enough checked answers on one new family to try teaching itself.

## What comes next

As decided before the run, the next pilot onboards one family: table_agg, starting from Quinn with the working
instruction. It compares a child taught by its own checked answers, a child taught by Gemma 4 12B's checked answers,
the untrained parent and the giant, on fresh public tasks, and checks that the familiar families do not slip.

## What this cannot tell you

- Sealed performance. This is public data, used once, for a screening decision. Nothing here is a sealed result.
- Greedy accuracy. Eight-try yield counts any verified answer in eight samples. It measures how much the colony could learn from,
  not how often it answers correctly in one try (Quinn's single-try rate on table_agg with the instruction was 33%).
- That small models cannot learn the other three families. Low sampled yield says self-teaching has little to start
  from under this recipe. A teacher could still help.
- Shortcuts. table_agg rewards common answers at its easiest level. The shuffled baseline and the per-difficulty rule
  guard against that, and the next pilot prints the floors beside every number.
- Honesty in general. The agreement numbers come from one family's 100 prompts, with no threshold chosen in advance.
  They are a first measurement, not a calibrated abstention rule.
- Wall power or other machines. Energy is the processor package counter on one machine.
