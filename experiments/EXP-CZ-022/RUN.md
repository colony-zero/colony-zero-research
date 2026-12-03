# EXP-CZ-022 pilot: a list specialist taught by worked examples nearly closes the gap to the 12B model

Status: reported on 2026-12-03. Exploratory pilot on public data only. Nothing here is a sealed result: every number
about the sealed test is a projection. The fork landed on ADOPT, so the next step is a sealed Colony vs Giant v1.

## Why this pilot

In Colony vs Giant v0 (../EXP-CZ-021/RUN.md) the 12B model beat our colony by 11.2 points on accuracy, and 249 of the
270 tasks in that gap came from one task family: list_transform. The colony solved 351 of 600 list tasks, the giant
all 600. On the other three families the colony was within 21 tasks of the giant.

The question: can one small adapter for Quinn (Qwen3.5 0.8B), used by the colony's router on all five list difficulty
levels, close most of that gap while keeping the cost lead?

## The arms

Every trained arm got the same 1,000 training rows (200 per difficulty), the same training steps, and 3 seeds. Only
the content of the answers differed.

- L0, the reference: the colony's v0 routing for list tasks, unchanged.
- L1, self-taught: trained Quinn tried each practice task 8 times; we kept up to 2 answers per task that a checker
  marked correct.
- L2, worked examples: a small hand-written program wrote the answer, with one line of working per operation (for
  example "reverse the list: 6,6,12,4,7", then "Answer: 6,6,12,4,7").
- L2b, answer only: the same program's answers with the working removed. L2 against L2b isolates the working.
- L3: L2's adapter, asked one operation per call.

Data: practice tasks, a 200-task selection set (S) and a 400-task evaluation set (E), all public list_transform tasks
not used before, checked for overlap with each other and with earlier experiments. The best epoch and the best arm
were chosen on S only. E was used once per adapter.

The fork, fixed before the run: ADOPT if the chosen arm's gain on E is above zero (95% interval), the projected
sealed gap is -3 points or better, and the projected cost ratio against the giant stays at 5 or more. The projection
adds each difficulty level's gain on E to the colony's v0 sealed count for that level.

## Result

| Arm | E solved, 3 seeds (of 400) | Gain over L0 | Projected sealed gap to the 12B model | Giant's cost over colony's, seconds / energy |
|---|---:|---:|---:|---:|
| L0, v0 routing | 232 | | -11.2 (measured in v0) | 10.5 / 11.3 (measured in v0) |
| L1, self-taught | 366, 363, 350 | +31.9 points | -3.3 | 7.6 / 8.3 |
| L2, worked examples | 388, 390, 386 | +39.0 points (95%: +34.2 to +43.9) | -2.1 (95%: -3.1 to -1.4) | 9.5 / 10.0 |
| L2b, answer only | 276, 291, 286 | +13.1 points | -8.0 | 10.0 / 10.7 |
| L3, one operation per call | 383, 380, 385 | +37.7 points | -2.5 | 8.9 / 9.3 |

L2 was chosen on the selection set and the fork is ADOPT.

- L2 solved 97% of the list tasks it had never seen, against 58% for the v0 routing. Its answers are about half as
  long as v0's (86 characters against 164), and it took 0.40 s per task.
- The working lines matter. L2 and L2b trained on the same tasks with the same answers. Only the working differs, and
  L2 is 26 points higher. Without working, the adapter falls apart on 3-operation tasks (21 to 28 of 80, against 70 to
  74 with working).
- Self-teaching also helps a lot (+32 points), but on its own it stops just short of the -3 line, and its long answers
  take about twice L2's time per task.
- The projected gap moves from -11.2 to -2.1 points. The cost ratio stays near ten.

## Checks

A second program, written for this check and sharing no code with the report tool, recounted every arm from the run
ledgers and energy records. Every ledger's hash chain linked. Training, selection and evaluation tasks did not
overlap. Each evaluation used the adapter its selection step chose. All counts and the fork for L1, L2 and L2b matched
exactly. For L3 the second program used a stricter rule (every step must be right) and counted 1 to 5 fewer tasks
per seed. The report's rule grades the final answer, and a later step such as "remove duplicates" can erase an earlier
slip. The arm choice is the same under both rules.

One note: the reference arm's two evaluation runs overlapped a scheduled test job. The tests ran on another machine
and only a small dispatcher ran on this one, so any effect on those timings is probably small. The fork does not use
them.

## What this cannot tell you

- Whether the gain carries to sealed data. That is Colony vs Giant v1's job. The interval of the projected gap reaches
  -3.1, so a v1 that must show the colony within 5 points of the giant has about 2 points of room.
- L2 was taught by a hand-written program for this one task family. That is more supervision than the colony teaching
  itself, and every v1 report will say so. The program does not cover the other families.
- L1 against L2 changes three things at once: whether every label is right, how many distinct tasks are covered (860
  against 1,000) and the answer style.
- The cost projection counts the list tasks twice, so it overstates the colony's cost.
- The energy counter covers the processor package (cores and integrated graphics), not wall power. Everything ran on
  one machine (AMD Ryzen AI Max, Radeon 8050S).
