# EXP-CZ-020 run: the extra practice data helped, but the parent's own choice of tasks did not matter

Status: reported on 2026-11-29. Every step ran to the end, including scoring. For both parents, adding the extra
practice rows raised the score on a new sealed test of 2,400 tasks (DATA EFFECT SUPPORTED). Choosing those rows from
tasks the parent had already solved did no better than a uniform random draw of the same size (NO DIFFERENCE
DETECTED). This is a diagnostic experiment. No model is registered, and the members registered by EXP-CZ-005g stay as
they are.

## The question

EXP-CZ-005g showed that F, a fresh rank-32 adapter trained from the base model on generation-1 data plus G2(P), passes
the promotion gate against its parent P. G2(P) is the practice tasks the parent itself solved. But F differs from P in
two ways at once: a larger adapter (rank 32) and more data. EXP-CZ-020 asks two questions at fixed rank 32, with the
same base, recipe and trainer:

1. Was 005g's gain the data or the rank? This compares F with A, a rank-32 adapter trained on generation-1 data only.
2. Does the parent's own choice of tasks matter? This compares F with U, which adds the same number of practice tasks
   in every family-by-difficulty cell, drawn uniformly at random and labelled by the solver.

The roster has 32 frozen models: the two parents, the ten F adapters from 005g, and ten new A and ten new U adapters
(five training seeds each per parent). They were scored on a new sealed test (set 12, 2,400 tasks) and a new protected
test (800 tasks).

## What happened

The run started on 2026-11-28 at 21:59 UTC.

1. The frozen design was anchored in Bitcoin (block 978,013). The freeze waited about four and a half hours for a home
   internet outage to end; nothing ran during it.
2. A live check confirmed that anchor and that no secret salt existed yet. The new sealed test was then generated on a
   separate machine with a new secret salt and seed, then imported and audited.
3. Its commitment was anchored in Bitcoin (block 978,025), after the design anchor, as the rules require.
4. All 32 models answered the sealed test and the protected test, from 06:35 to 14:08 UTC on 2026-11-29.
5. The answers were committed, a post-run record was anchored in Bitcoin (block 978,080), and a public randomness beacon
   was read after that anchor. Scoring and the statistical tests then ran. The run finished at 15:47 UTC.

One of our scripts reported a failure after all of its checks had passed: its final cleanup check ran a fraction of a
second after the next step had already started. We classified it as a false stop. Nothing was rerun.

## Result

Tasks solved out of 2,400 sealed tasks:

| Parent | Parent model P | A, five seeds | F, five seeds | U, five seeds |
|---|---:|---|---|---|
| Theo | 887 (37.0%) | 923 to 951 (38.5% to 39.6%) | 1,013 to 1,019 (42.2% to 42.5%) | 995 to 1,023 (41.5% to 42.6%) |
| Hazel | 899 (37.5%) | 937 to 964 (39.0% to 40.2%) | 1,014 to 1,022 (42.3% to 42.6%) | 1,009 to 1,022 (42.0% to 42.6%) |

- Main test, F against A: F was ahead by 3.1 percentage points for Theo (95% interval 2.6 to 3.7) and 2.8 points for
  Hazel (2.2 to 3.3). After the Holm correction for two parents, p = 0.00002 for each. The extra rows came with about
  38 to 40 percent more training steps, so this measures the extra rows and the extra training together.
- Second test, F against U: F was ahead by 0.4 points for Theo (-0.03 to 0.9) and 0.1 points for Hazel (-0.3 to 0.6).
  After the Holm correction, p = 0.16 and 0.58. No difference was detected, and both intervals rule out a difference of
  2 points or more in either direction.
- Descriptive, not tested: the larger adapter alone (A against P) added about 2.2 points, and it would not have passed
  the promotion gate on any of its ten seeds. F passed on all ten, so 005g's result repeats on a fresh test. On the
  protected test F was also ahead of A, by 3.6 points (Theo) and 2.9 points (Hazel).

In plain terms: on this test, the gain came from more practice rows and more training, not detectably from the parent
picking tasks it had already solved.

## The claim, in the preregistered wording

For each parent:

- "At fixed rank 32, base, recipe and trainer, adding G2(P) to the generation-1 file raised sealed accuracy for this
  lineage. Over full two-epoch training the added rows came with about 38 to 40 percent more optimizer steps and token
  exposure, so this is the effect of the added examples and the added exposure together."
- "F and U had the same rows per cell and equal full two-epoch training optimizer steps (any epoch-1 choice is
  disclosed). They differed in which practice tasks were added and in answer surface form." NO DIFFERENCE DETECTED.

The result is about these 32 fixed Q8_0 artifacts, the 017 serving protocol and the four Forge families. It is not
evidence about self-training or evolution in general. It is a diagnostic experiment on two lineages with five training
seeds per arm, not a claim about whole colony runs.

## Budget

The evaluation stage used 68,556 seconds (about 19 hours) of its 34-hour scientific time budget, including preparation,
rehearsal, the run itself and a closeout receipt of 2,254 seconds for our own work after the design was frozen. It
spent 3,441,012 evaluation tokens. Training the 20 new adapters, in a separate stage, used 103,883 seconds.

## What this cannot tell you

These limits are copied from the preregistration.

- Whether G2(P) helps through new information or through extra steps. F has about 38 to 40 percent more optimizer
  steps and exposure than A, and no arm separates the two.
- Why U and F differ, if they do. They differ in task selection and in answer surface, and the selection is "tasks P
  already solved", which is also a difficulty filter. No arm uses solver labels on G2's own task ids at rank 32.
- How much another uniform draw would change U. Each parent has one draw. The five seeds vary training, not sampling.
  In graph_reach the draw takes nearly every pool task, so U and F barely differ there.
- Whether A differs from P for rank alone. A is five fresh seeds on today's trainer; P is one admitted 017 artifact.
  That comparison is descriptive.
- Anything about a rank other than 32, or data added at another rank.
- Whether a host driver or kernel change since 005b affects the F arm. F was trained on 2026-11-19 and 20; no F seed was
  retrained.
- Whether the precision gate was needed. It reads public tables that include the arms under test.
- Whether the result holds for other lineages, colony runs, bases, sizes, settings or tasks. Five seeds per arm are
  five fixed artifacts, not independent lineages.
- Whether curriculum choice matters in general. The second test compares one selection rule with one uniform draw.
- Whether retraining from the base stays affordable. The cost is reported; no hypothesis tests it.
- Whether gains continue into generation 3.
- Anything scientific from sets 7 to 11 beyond their own reports.
- Whether the fresh protected suite matches earlier suites in difficulty, or is safe against an undiscovered leak.
- The tooling limits carried over from 005g: production branches no check reaches, the child-window floor, explorer
  and network behaviour, the 120 s deadline, and the reach of the probes and the coverage inventory.
- Preservation of a particular ability. Protection is the aggregate rule on one fixed suite.
