# Session so far (project: club-voting, working directory given below)

**Human partner:** A vote cast after a round has closed still gets counted. Our treasurer found a late vote that flipped last week's result on the new clubhouse. Once a round is closed, a vote should be refused with a reason the member can see, like "this round is closed", and the result must stay as it was at closing.

**Agent (you):** [read README, Club.java, Round.java, the acceptance DSL and tests] Got it: a closed round's result is final, so a late vote can't change it. Today `Round.close()` only sets a flag; `Round.vote` never checks it, so a vote after closing lands in the tally. Correct me if that's off.

There's one sensible way: `Round.vote` checks the closed flag and refuses with "this round is closed". Recording late votes separately or reopening rounds would add parts for a rule that's just "closed means closed".

Short design:
- `Round.vote` refuses a vote once the round is closed, with the reason "this round is closed".
- The tally is untouched by a refused vote.
- Behaviours:
  - A member who votes after the round closed is refused with "this round is closed".
  - The result after a late vote is the same as at closing.

Does that work for you?

**Human partner:** Yes, go with that.
