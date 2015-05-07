# Computing Voting Results

ExceedVote needs to compute the results of voting and rating.  Let's examine Voting first.

To compute the voting results, we need a specification:
| _How are votes counted and winning contestants determined?_

In some past Exceed Camps a simple sum of votes was used.  But in some years, staff votes
had a weight of 3 and faculty votes had a weight of 5 times student votes.  In order to
have more awards, it has also been suggested to have a "Staff Choice" award, similar to
the "editor's choice" or "critics choice" awards in other events.

## Designing Responsibilities

* What behavior do you need to make results calculation flexible and efficient?
* What class should perform this behavior?

### Forces
1. There are more than one possible scoring methods.
2. The method may not be known until almost the end of Exceed Camp.
3. Customer may want to add or modify the scoring method in the future.

### Solution
What's your solution?

There's more than one acceptable solution, but you should try to apply
design principles and seek ideas from design patterns.