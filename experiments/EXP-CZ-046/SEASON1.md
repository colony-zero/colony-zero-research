# EXP-CZ-046 season one: the first evolving generation

Status: reported on 2026-12-29. Verdict: no child was good enough. The colony is unchanged.

This was the first season of a colony that can evolve. Each season has two breeding rounds and one final exam. In a
round, four children are trained from one parent and tested against today's specialist. The best child that passes
becomes the next parent. The winner of round two takes the final exam once. The rules were fixed before the season
opened.

The specialist was the table member. It is good at sums over small tables, but it cannot tell when a question has no
answer because no row matches. The children were trained to say "I don't know" there, without losing ordinary answers.

## Result

The season stopped after round one, because no child passed all five checks.

| | Ordinary questions right, of 1,000 | Trick-question pairs, of 50 | Extra unanswered | Time per question |
|---|---:|---:|---:|---:|
| Today's specialist | 953 | 0 | | 1.00 |
| Child A, gentle training | 917 | 17 | 40 | 2.22 |
| Child B, strong training | 928 | 48 | 25 | 1.04 |
| Child C, gentle training | 921 | 1 | 41 | 2.12 |
| Child D, strong training | 948 | 49 | 12 | 1.02 |
| Needed | at most 10 fewer | 45 | 4 at most | 1.10 at most |

A trick-question pair is two nearly equal tables. One has an answer and one has none. The member must solve the first
and say "I don't know" to the second.

Child D passed four of the five checks. It failed because it left too many ordinary questions unanswered.

## Where the best child was too careful

Child D left 19 ordinary questions unanswered. It said "I don't know" to 16 of them. In the other three, its repeated
tries did not agree. All 19 had exactly one matching row in the table. Today's specialist got every one of them right.
On the 754 questions with two or more matching rows, child D left nothing unanswered.

We only noticed this pattern after the test, so it is a lead and not a finding. A likely reason is that one matching
row looks a lot like none.

## A close call with the clock

The test of the four children had a time limit of 9,902 seconds. It finished with 63 seconds left. The two children
with gentle training needed far more second tries than we had planned for. While it was still running, and before
anyone had seen a score, we wrote down that hitting the limit would end the season with no second attempt.

## What comes next

- The final exam questions were never drawn. The season's one chance is still spent, and the next season has to pass a
  stricter exam.
- First we will look at lessons that show "no match" and "exactly one match" side by side.

An independent recount from the raw answers agreed with every number here.

## What this cannot tell you

- Whether the best child would have passed a final exam. It never took one.
- Why it was too careful. The pattern is clear on this test, but the cause is not proven.
- How other training settings would do. There were two strengths, with two children each.
