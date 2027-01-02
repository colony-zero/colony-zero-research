# EXP-CZ-057: how long can a table get?

Status: complete on 2027-01-02. This is a map for the next test. It makes no claim about a member.

## Why

Our new table member gets 98 of 100 short tables right. So there is hardly anything left that a second member could help with. We looked for
a length where help can matter.

## What we did

- The same kind of question on tables of 7, 14, 21 and 28 rows: keep the rows that meet two conditions, then count them, add up their values
  or name the largest value.
- 160 tables for each length, and 20 pairs with a trap: the question promises a matching row, but there is none. The right reply is then
  "I don't know".
- The new member decides. The older one answers the same tables as a comparison.
- The rule was fixed before the first reply: stop at the first length where the new member gets 80 to 128 of 160 right.
- All tables were drawn and fixed before the run. None had been used before.

## Result: 21 rows

| Right | 7 rows | 14 rows | 21 rows |
|---|---:|---:|---:|
| New member, of 160 | 153 | 142 | 109 |
| Counting, of 54 | 52 | 51 | 42 |
| Adding, of 53 | 48 | 44 | 24 |
| Largest value, of 53 | 53 | 47 | 43 |
| New member, traps of 20 | 19 | 20 | 18 |
| Older member, of 160 | 149 | 121 | 99 |

28 rows was not needed.

## What we noticed afterwards

These points were not planned. They are leads, not results.

- At 21 rows the new member mostly finds the right rows. 37 of its 51 misses kept exactly the right ones. It then loses a value in a long
  sum or copies one wrongly.
- Asking again helps little. In 22 of the 51 misses, two more tries gave the same wrong number.
- The two members often fail on different tables. On 134 of 160 at least one of them was right. That is the most a pair could reach if it
  always picked the right one of their two first replies.

## What went wrong

- A first version of the test left out the line that tells members to work step by step. A review found it before any member was asked.
- After the run a script error kept the final read-back from starting. We ran it by hand on the same files. It gave the same result, and so
  did a separate count.

## What comes next

A small open test in which one member sees another one's work: rows of 21, adding only.
