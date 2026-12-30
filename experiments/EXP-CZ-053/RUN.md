# EXP-CZ-053: a longer training schedule cures the refusals

Status: complete on 2026-12-30. Verdict: passed. The longer schedule goes on to a bigger check. The live colony is unchanged.

Our trained children had a bad habit. They learned to spot broken questions, but then refused good ones too, above all the
easy ones where exactly one row matches. In EXP-CZ-050, better lessons helped but did not work every time. So we tested the
training schedule.

## How it worked

Both versions used the same lessons, the same parent, the same order and the same random seed.

- **Short:** one pass over the lessons, 32 training steps. The learning rate falls almost to zero by the end.
- **Long:** planned for two passes, 64 steps, so the learning rate falls more slowly. We tested the child halfway, after 32
  steps, and again at the end.

So the short child and the halfway child had seen the same lessons the same number of times. Only the learning rate
differed. We did this in three separate blocks, each with new lessons and new tables, and fixed the pass marks first.

## Result

| All three blocks together | Parent | Short | Long, halfway | Long, full |
|---|---:|---:|---:|---:|
| Easy one-match questions right, of 480 | 478 | 233 | **476** | 470 |
| Good questions refused, block by block (limit 16) | 0, 0, 0 | 49, 45, 151 | **2, 0, 0** | 2, 0, 7 |
| Both questions of a pair handled, of 150 | 0 | 142 | **148** | 147 |
| Ordinary tables right, of 900 | 863 | 841 | **874** | 881 |
| Time on ordinary tables, parent = 1 | 1 | 1.05 | **1.01** | 1.04 |

Both versions of the long schedule met every mark in all three blocks. The rule we had fixed picks the halfway child when
both pass.

## What this does and does not show

- The schedule was the cause here. Lessons, order and number of steps were the same.
- Our short training had stopped learning too early. We had used it since season one.
- The children now keep the new skill and lose nothing on ordinary tables. They were slightly better than their parent there:
  35 tables gained, 24 lost. That is a small difference, and a larger test has to confirm it.
- Three children per version is still a small number.
- All tables were one kind of small table question.

## What comes next

A bigger check on new tables. If it holds, this recipe can breed the second season.
