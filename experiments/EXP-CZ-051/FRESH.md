# EXP-CZ-051, fresh test: suspended, no verdict

Status: run on 2026-12-30. Verdict: none. The run finished, but one of its own checks failed, so its scores decide nothing.

The question was whether our better member, asked three times with the rows in another order each time, beats EXP-CZ-049's
method on 768 tables nobody had seen.

## What went wrong

At the end we ask twelve of the calls again on a freshly started server. We had fixed a strict rule beforehand: every reply
must come back word for word. Eleven did. One listed an extra row in its working and then gave the same final answer.

That is enough to suspend the run. We wrote the rule, so we keep it. No winner is named.

## The scores, for the record

| 576 hard tables | Right | Wrong | Declined | Net points |
|---|---:|---:|---:|---:|
| EXP-CZ-049's method | 422 | 14 | 140 | 394 |
| Better member, three times | 465 | 13 | 98 | 439 |

These numbers would have met every mark we had set. **That is not a pass.** If we dropped a rule after seeing that it cost
us a good result, our other rules would mean nothing.

## What we learned

- The same question can come back with slightly different wording when the server answers calls in another order. We had
  seen tiny shifts in probabilities before, and now a change in the text itself.
- Our rule tested the wrong thing. The method uses only the final answer, not the wording around it. A better rule repeats
  more calls and counts changed answers.

## What comes next

A second attempt on new tables, with a better repeat rule fixed before it starts. Its report will say that the scores above
were already known. The live colony is unchanged.
