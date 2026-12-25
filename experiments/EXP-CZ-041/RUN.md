# EXP-CZ-041 run: lessons written by a program fixed the colony's two weakest families

Status: reported on 2026-12-25. A pilot on public data only. Label: ADVANCED for both families (each passed the rule
fixed before the run).

In the sealed rematch EXP-CZ-040 (../EXP-CZ-040/RUN.md), the colony trailed Gemma 4 12B mostly on two kinds of
problem: grid walking and interval merging. Both specialists had been taught by Gemma's worked answers. The date
specialist had the same weakness until EXP-CZ-037 to 039 rewrote its lessons with a program, and then it beat Gemma.
This run tried the same recipe on the other two.

## The question

On the same 500 training problems that taught the current specialists, do lessons written by a solver program, with
every reason shown before its decision, make better specialists?

1. Only the lesson text changed. The training problems were the exact ones used before, and Gemma was not called.
2. A solver wrote each lesson and checked every line. For grid walking, each step names the current heading and the
   turn rule before the new heading, and the axis and sign before each new coordinate. For interval merging, the
   intervals are sorted one pick at a time, keeping duplicates, and each comparison is written before the merge or
   the new interval it decides.
3. Every lesson fit in 400 tokens. The longest grid lesson was 273 tokens and the longest interval lesson 367.
   Several of Gemma's interval answers had run past the 512-token answer limit.
4. For each family, three seeds were trained for four rounds. The best of six candidates was picked on 200 fresh
   tasks. It was then tested once against the current specialist on 400 fresh tasks, 80 per difficulty level, plus
   160 more fresh level 5 tasks.

The rule, fixed before the run, judged each family on its own. The new specialist had to:

- solve at least 12 more of the 400 tasks for grids, or 20 more for intervals, with a one-sided 95% lower bound above
  zero;
- lose almost nothing on levels 1 to 3 (for grids at most 1 per level and 2 in total; for intervals at most 2 per
  level and 4 in total);
- do clearly better across all 240 level 5 tasks, with a lower bound of at least 8 points for grids and 5 points for
  intervals;
- hit the answer length limit on 1% of answers or fewer, and cost no more than 1.25 times as much per solved task;
- leave the colony's answers to 800 fresh familiar tasks, and to fresh date and table tasks, exactly as before.

## What happened

The run used one desktop machine (AMD Ryzen AI Max, integrated Radeon 8050S). It took 11.2 hours of a 24-hour
ceiling and 2.5 megajoules of processor package energy. Fifteen metered phases, one attempt each, no stops.

## Result

Test, 400 fresh tasks per family, the same tasks for both specialists:

| Level | Grid, new | Grid, current | Interval, new | Interval, current |
|---|---:|---:|---:|---:|
| 1 | 80 | 80 | 80 | 75 |
| 2 | 80 | 79 | 80 | 77 |
| 3 | 80 | 80 | 79 | 66 |
| 4 | 80 | 64 | 78 | 58 |
| 5 | 79 | 68 | 77 | 60 |
| Total | 399 (99.75%) | 371 (92.75%) | 394 (98.5%) | 336 (84.0%) |

- Grid walking: 28 more solved, with a lower bound of +20. Across all 240 level 5 tasks, 239 against 185. It cost
  0.91 times as much energy per solved task.
- Interval merging: 58 more solved, with a lower bound of +46. Across all 240 level 5 tasks, 233 against 188. It never
  hit the length limit, where the current specialist hit it 55 times in 560 answers. It cost 0.58 times as much
  energy per solved task, because its answers are shorter.
- Both passed every part of the rule. The colony answered all 800 familiar tasks, and the fresh date and table tasks,
  exactly as before.

In plain terms: the small model could already do these problems. Gemma's lessons were long and sometimes skipped the
reason for a step. Short lessons that show each reason first taught it better, and the new specialists are cheaper
to run too.

## What comes next

Both new specialists join the colony, and the old ones are kept as a fallback.

On public numbers, the four specialists for the newer families now solve 1,579 of 1,600 tasks (98.7%), against about
95.5% for Gemma's earlier public score. These come from different task sets, so they are a forecast, not a result.

The next run teaches the colony to say "I don't know" instead of guessing (EXP-CZ-042). A sealed rematch aiming to
beat Gemma, not just stay close, is now worth weighing.

## What this cannot tell you

- Sealed performance. Everything here is public data.
- That the colony taught itself. A person wrote the lesson programs.
- Whether this method beats others in general. Three seeds per family is a pilot.
- Energy at the wall or on other machines. Energy is the processor package counter on one machine.
