# EXP-CZ-049: answer twice and compare

Status: reported on 2026-12-29. Verdict: passed. The method now goes to a sealed confirmation. The live colony is
unchanged until then.

A member can be wrong and sound sure of itself. Does it help to let it answer twice, with the table's rows in a
different order the second time, and to trust the answer only when the two agree?

## How it worked

One member, the colony's table specialist, answered every table. Three ways of settling on an answer shared the same
recorded answers:

- **Today's rule.** One answer. If the member's own confidence is low, it tries twice more and may decline.
- **Ask again.** Two answers with the rows in the same order. If they differ, a third answer decides, or the member
  declines.
- **Ask in another order.** The same, but the second and third answers see the rows in another order.

A right answer earned 1 point and a wrong one cost 2. "I don't know" earned 0. The rules, the tables and the pass marks
were fixed before any table was drawn.

The main benchmark has 896 fresh tables: 512 hard ones, with six rows to find and combine, and 384 ordinary ones.

## Result

| 896 tables | Right | Wrong | Declined | Net points | Model time |
|---|---:|---:|---:|---:|---:|
| Today's rule | 667 | 168 | 61 | 331 | 2,049 s |
| Ask again, same order | 677 | 92 | 127 | 493 | 3,080 s |
| **Ask in another order** | **727** | **26** | 143 | **675** | 3,146 s |

Both planned comparisons passed. Another order beat the same order by 20 points per 100 tables. It beat today's rule by
38 points per 100 tables.

The gain comes from the hard tables:

| | Right | Wrong | Declined | Net points |
|---|---:|---:|---:|---:|
| Hard (512), today's rule | 304 | 151 | 57 | 2 |
| Hard (512), another order | 361 | 16 | 135 | 329 |
| Ordinary (384), today's rule | 363 | 17 | 4 | 329 |
| Ordinary (384), another order | 366 | 10 | 8 | 346 |

**Agreement was a good sign on both kinds.** When the first two answers agreed, 204 of 207 were right on the hard tables
and 348 of 352 on the ordinary ones. Asking again in the same order was a weaker check: 230 of 272 agreed answers were
right on the hard tables.

**A trained member did well alone.** For comparison, the member trained in EXP-CZ-044 answered every table once. It got 379
of the 512 hard tables and 380 of the 384 ordinary ones right, with 136 wrong in all. This was planned as a side report,
so it is a lead and not a finding.

## Where it falls short

- **It costs more.** It used about one and a half times the model time of today's rule. On ordinary tables the gain is
  small, and today's rule earns more points per second there. By a rule set in advance, we therefore do not recommend it
  for ordinary tables.
- **It cannot tell when a question is broken.** 64 extra questions said that at least one row matched when none did. The
  two answers still agreed on a number 37 times. Agreement does not show that the question made sense, so this method must
  not be used alone where nobody has checked that. The member trained in EXP-CZ-044 said "I don't know" to all 64.
- **It declines more often:** 143 tables against 61.

## What this does and does not show

- Row order and the way the answer is generated changed together. We do not claim an effect of the order alone.
- The test is a large-sample one. For one fixed set of tables built to be awkward, it would pass 5.67% of the time with no
  real gain. A stricter test, reported beside it and deciding nothing, agreed on both comparisons.
- Four hard tables for every three ordinary ones is our benchmark. It is not an estimate of real use.
- The numbers come from one member on one kind of task, on one computer.

## One stopped attempt

The first launch stopped after four minutes, before any table was drawn. A check asked for exactly equal confidence
numbers from two servers. The answers were the same, but the numbers differed by up to 0.0007. We changed the check to
compare answers and decisions, and allowed a drift of up to 0.01 in the numbers. The change was reviewed before the second
launch. In that run the drift stayed below 0.005, and every repeated answer and decision matched.

## What comes next

A sealed confirmation on tables nobody has seen. We also want to know whether a member can learn from its own settled
answers, so that it gets there in one try.
