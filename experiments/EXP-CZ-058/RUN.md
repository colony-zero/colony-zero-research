# EXP-CZ-058: does sharing a long sum help?

Status: complete on 2027-01-02. An open pilot on public tables. It passed, and that means one thing: a sealed test is worth doing.

## Why

On tables of 21 rows our new member mostly finds the right rows and then loses a value while adding (EXP-CZ-057). So we cut the work into
pieces.

## What we did

160 new tables with 21 rows. Each asks for the sum of the rows that meet two conditions.

- **The team:** one call gets rows 1 to 11, a second gets rows 12 to 21. Each delivers only its subtotal. A third call gets the two numbers
  and adds them. All three calls go to the same member.
- **The strongest single worker:** the same member solves the whole table three times, each time with the rows in another order. Two equal
  answers win. That is also three calls.
- **Today's colony:** one reply, and two more tries when the member is unsure.
- **For comparison:** the same team with our older member on one of the two halves.

A half can hold no matching row. The member should then say "I don't know", and the team counts it as zero.

The tables and the rule were fixed before the first reply: the team had to rescue at least 16 more tables than it spoiled, give no more wrong
numbers, and beat today's colony.

## Result

| Of 160 tables | Right | Wrong | No usable answer |
|---|---:|---:|---:|
| Team of three calls | 129 | 31 | 0 |
| Team with the older member on one half | 102 | 56 | 2 |
| Strongest single worker | 82 | 78 | 0 |
| Today's colony | 67 | 84 | 9 |

Against the strongest single worker the team rescued 56 tables and spoiled 9. It wrote 40% as many tokens and needed 40% of the time.

## What we noticed afterwards

These points were not part of the test.

- The gain comes from long sums. With nine or more values to add, the team got 42 of 56 right, the single worker 11. With four or fewer it was
  58 and 55 of 70.
- The third call added its two numbers correctly all 160 times. Every miss came from a wrong half.
- The member said "I don't know" for 30 of 36 empty halves, and never for a half that had matching rows.
- The older member had 25 of the 36 empty halves by chance. It never learned to say "I don't know".

## What this does not show

- The three calls go to one and the same member. This is shared work with passed numbers. Nobody discussed anything.
- A program cuts the table. No member decided to ask for help.
- It is one kind of question at one length, and this member is weak at just this.

## What comes next

A sealed test with new tables. Nothing in the colony changes before that.
