# EXP-CZ-032 run: the colony swapped in a better child for its grid specialist

Status: reported on 2026-12-13. A qualification check on public data only. Label: ADVANCED (the longer-trained grid
specialist replaces the old one in its slot; the old one is kept for rollback).

The previous run (../EXP-CZ-031/RUN.md) found that training the grid_walk specialist for four rounds instead of two
lifted it from 67% to 91%. That was one diagnostic, and it chose the better round on its own selection set. Before the
colony uses that exact version, it had to pass the same checks the original specialist passed, on tasks nobody had seen.

## The question

The frozen four-round version faced four comparators on 400 new grid_walk tasks, 80 per difficulty level, one greedy
answer each: the current grid specialist, the colony member Quinn with the working instruction, base Quinn with the
instruction, and Gemma 4 12B. Nothing was retrained or reselected.

All of these had to hold, fixed before the run:

1. It solves at least 40 more tasks than the current specialist, with a one-sided 95% lower bound above zero.
2. It does the same against the colony member with the instruction, and has a lower bound above zero against base Quinn.
3. With the new version in the grid slot, the colony routes and answers 800 new familiar-family tasks exactly as before,
   sending none of them to a specialist.
4. Three almost-grid prompts in the wrong format go to the old members, and six requests in a fixed order (grid, table,
   other members) each load the right model.

Gemma's score was measured for comparison only and could not decide the result.

## What happened

The run took 2.2 hours of a 3-hour ceiling and 0.69 megajoules of processor package energy on one desktop machine
(AMD Ryzen AI Max, integrated Radeon 8050S). It ran in five metered phases and stopped for nothing. A closing check
replayed the evidence without new model calls. No deviation from the frozen plan.

## Result

grid_walk, 400 new tasks, the same tasks for every system:

| System | Solved | Level 4 | Level 5 | Seconds per solved task | Package joules per solved task |
|---|---:|---:|---:|---:|---:|
| Gemma 4 12B | 400 (100%) | 100% | 100% | 8.92 | 832 |
| New grid specialist (four rounds) | 371 (92.75%) | 88.75% | 75% | 1.01 | 88 |
| Old grid specialist (two rounds) | 257 (64.25%) | 46.25% | 22.5% | 1.48 | 129 |
| Base Quinn with the instruction | 43 (10.75%) | 5% | 2.5% | 13.76 | 1,155 |
| Quinn member with the instruction | 42 (10.5%) | 2.5% | 1.25% | 15.71 | 1,257 |

- Every check passed. Against the old specialist the new one gained 121 tasks and lost 7, a net 114 (lower bound +24.75
  points). Against the colony member and base Quinn the margins were about 330 tasks each.
- Levels 1 to 3 were perfect. All 29 tasks it still misses that Gemma solves are at levels 4 and 5.
- On 800 new familiar-family tasks the colony gave the same route and the same answer as before on every one (755
  correct) and sent none to a specialist. The wrong-format prompts and the six ordered requests behaved as required.
- Each answer costs about the same as before (0.94 seconds and 81 joules). More of them are right, so a solved task costs
  about a third less, and about a ninth of Gemma's time and energy.
- It is still only a grid specialist. Asked directly about graph_reach, a yes/no family, it solved 104 of 200 against
  base Quinn's 158. That is why the colony routes only grid prompts to it.

In plain terms: for the first time the colony replaced one of its learned parts with a better child, and proved the swap
first on fresh work. The old specialist stays on file so the change can be undone.

## What comes next

Agreed with two reviewers: the colony now onboards date_arith the same way, with Gemma's checked answers, three training
seeds and four rounds each, fixed in advance. After that, a short test of whether a longer answer limit lets Gemma write
usable interval_merge answers.

## What this cannot tell you

- Whether the gain repeats for other training seeds. This qualifies one frozen version; it does not prove the method.
- Sealed performance. Everything here is public data.
- Live serving beyond these runs. The colony's experiment runners load the new version; the next run checks the first
  load through the new record before calling it deployed.
- Autonomy. The specialist learned from a 12B teacher.
- Other machines or wall power. Energy is the processor package counter on one machine.
