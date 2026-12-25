# EXP-CZ-040 run: on fresh sealed tasks, the colony kept within 5 points of Gemma 4 12B at one eleventh of the energy

Status: reported on 2026-12-25. A sealed test. Labels: NON-INFERIOR (within the 5-point margin) and FIVE-FOLD SHOWN (at
least five times cheaper). Both parts of the headline rule passed.

EXP-CZ-026 (../EXP-CZ-026/RUN.md) gave the colony four task families it had never been trained on, and it failed them
badly. Runs EXP-CZ-029 to EXP-CZ-039 then taught one small specialist for each of the four families. This run asks the
question again, on fresh sealed tasks.

## The question

Is the colony of small trained models within 5 points of Gemma 4 12B on the four new families, while staying at least
five times cheaper per solved task?

1. The colony is a router plus three small base models of 0.45 to 0.8 billion parameters, each with small trained
   adapters. The giant is Gemma 4 12B. Both ran on the same machine with the same prompts.
2. 2,400 sealed tasks covered the four new families (date arithmetic, grid walking, interval merging and table
   sums), with 120 tasks at each of five difficulty levels.
3. 2,400 more sealed tasks covered the four familiar families from earlier runs, to check that nothing had been lost.

The rule was fixed before the run. Two tests had to pass, with a correction for testing twice (Holm):

- H1: the colony's solve rate on the new families is no more than 5 points below Gemma's, with a one-sided 95% lower
  bound above minus 5 points.
- H2: per solved task, the colony costs at least five times less, in both seconds and energy, with 95% lower bounds
  above five.
- H3, a secondary check: on the familiar families the colony is also within 5 points.

## How the tasks were kept honest

- A full rehearsal on 400 public tasks ran first, and it was ruled on before any sealed task existed.
- The design was frozen, and its fingerprint was timestamped on the Bitcoin blockchain.
- The sealed tasks were then drawn once, on a separate machine that holds the secret keys. The draw was checked to
  share nothing with ten earlier draws, and its fingerprint was timestamped too.
- The answers from the first window were timestamped before the second window started. All answers were timestamped
  before scoring.
- Two separate scoring programs graded the answers, and they agreed exactly.
- The four timestamped records and their Bitcoin proofs are public in ../../commitments/EXP-CZ-040. Each proof can
  be checked with OpenTimestamps (Bitcoin blocks 981,347, 981,356, 981,465 and 981,528).

## What happened

The first attempt, on 22 and 23 December, did not finish. Its first window completed. In the second window, a public
website used for the timestamp checks kept timing out. The run then lost the spare time it had reserved, and its own
safety rule refused to start any job that might overrun. Nothing was scored and nothing was opened, and those tasks are
retired. The cause was a slow route from the machine to that website over IPv4. Turning on IPv6 for the check fixed
it.

The second attempt drew fresh tasks and ran from 23 to 25 December on one desktop machine (AMD Ryzen AI Max,
integrated Radeon 8050S). All 48 jobs finished on their first attempt. The first attempt's results are not pooled with
these.

## Result

New families, 2,400 sealed tasks:

| | Colony | Gemma 4 12B |
|---|---:|---:|
| Solved | 2,231 (92.96%) | 2,289 (95.38%) |
| Seconds, all tasks | 3,347 | 31,959 |
| Energy, all tasks | 276 kJ | 3,175 kJ |
| Seconds per solved task | 1.50 | 13.96 |
| Energy per solved task | 124 J | 1,387 J |

- The colony was 2.42 points behind. The 95% interval runs from 3.67 to 1.19 points behind, so the lower bound clears
  the 5-point margin. H1 passed (Holm-adjusted p = 0.00009).
- Per solved task it used 11.2 times less energy and 9.3 times less time, with lower bounds of 11.0 and 9.2. H2
  passed.
- On 86 tasks only the colony was right, and on 144 only Gemma was. Both missed 25.

By family, solved out of 600:

| Family | Colony | Gemma 4 12B |
|---|---:|---:|
| Date arithmetic | 594 | 552 |
| Grid walking | 556 | 600 |
| Interval merging | 508 | 544 |
| Table sums | 573 | 593 |

The date specialist, rebuilt over the last three runs, beat Gemma on dates. Grid walking and interval merging are where
the colony still trails.

Familiar families, 2,400 sealed tasks: the colony solved 2,270 (94.58%) and Gemma 2,302 (95.92%). The colony was 1.33
points behind, with a lower bound of 2.08 points behind. H3 passed.

In plain terms: a team of models each at most one fifteenth of Gemma's size nearly matched it on new kinds of problems,
and used about a tenth of the energy and time.

## What comes next

This answers the Colony vs Giant question within its fixed scope. Any wider claim needs an independent replication on
other hardware. The next run will be chosen with the reviewers.

## What this cannot tell you

- That the colony is as accurate as Gemma. It is still behind on both task sets. The claim is "within 5 points", not
  "better".
- Anything beyond these eight task families. Each specialist was taught for its family.
- Other machines, or energy at the wall. Energy is the processor package counter on one machine.
- Anything about the first attempt's tasks. They were retired unscored.
- The cost of training. Only the test runs are counted, not the training and selection that built the specialists.
- Live serving. Jobs ran in batches with each model loaded once per batch, not swapped for every request.
- Real task mixes. Every family and level counted equally, on generated tasks.
- General intelligence. This is a narrow benchmark result.
