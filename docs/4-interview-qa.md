# Orchestrate AI Interview - Questions and Answers

HackerRank Orchestrate, December 2026. The 30-minute voice interview with the AI judge, recorded on 13 December 2026 straight after the session. The questions are the judge's; the answers are the ones given, cleaned up only where a spoken answer repeats itself.

## 1. Give me a quick two-minute pitch: what you built, what problem it solves, who it is for

I built a campaign budget agent. It takes a client request - which ads to fund, in which scope, and how to split the remaining budget - and answers it in one unattended run. My last run did 500 requests without me touching it.

The problem it solves: this work is slow and easy to get wrong by hand. Someone has to read the briefs, the delivery reports and the spend caps, then do the arithmetic. With 500 requests that is days of work and a lot of small mistakes.

It works in three parts. It retrieves the evidence with tools, so the numbers come from the data. It asks the model only for the decision, not the maths. Then it checks its own work: a separate pass recomputes every number from the data, so a wrong answer fails instead of passing quietly.

On the last run: 500 requests, 496 passed, 2 warned, 2 failed. The two failures were real, and each one led to a prompt fix. It runs unattended, it made 158 model calls, and the whole batch cost about two dollars.

It is for performance marketing teams and small agencies that run many small campaigns and cannot afford a person reading every single one.

## 2. In plain words, what does your agent recommend for a client, and who is that client?

For each client request, the agent decides which ads should keep getting money, and how much of the remaining budget each one gets. The output is a simple list - campaign, scope, and the amount - with the record IDs it used.

The client is an advertiser: a marketing team or a small agency running the campaigns. They send the request, the agent sends back the split.

## 3. What does the agent output for each marketing request?

One row per request, in JSON. Each row has three parts:

1. The decision - which campaigns and scopes get budget, and how much each one gets.
2. The numbers behind it - cost per qualifying outcome and the secondary rate, recomputed from the records that were visible at that request's cutoff.
3. The evidence - the record IDs it used, so every claim can be traced back.

So the whole file is 500 rows, and a separate validator checks the format before I submit it.

## 4. Why did you choose to enforce those limits in code?

Because a model can be right 99 times and wrong once, and one wrong number in a budget is a real problem.

So the model only picks which campaigns to fund. The hard limits - eligible scopes, budget, caps - are checked and fixed in code after it answers, and every fix goes into the run log.

A rule in a prompt is a suggestion. A rule in code is a guarantee.

## 5. If the code trims an allocation to fit the budget, what happens to the rationale the model wrote? Does it still describe the original plan?

Fair question. The numbers are not written by the model. It reads the data with a tool and does the arithmetic with a calculator call, so the figures come from the data, not from the prose. What can go stale is the sentence around them.

I log every adjustment with the before and after, but I did not regenerate the rationale afterwards. That is a real gap, and the fix is to rewrite the summary after any change.

## 6. What would regenerating cost, in calls and time? Every row or only the trimmed ones?

Only the trimmed rows. Regenerating all 500 would double the calls for nothing, because most rows never change.

In my last run 12 of 500 rows needed an adjustment, on top of 158 model calls. So that is 12 more calls - about 8 percent more, roughly 20 cents and a minute or two on a batch that already takes about 20 minutes. Cheap.

The cost I would actually worry about is correctness, not money. A second call can come back with a different number from the one I just fixed. So I would hand the trimmed row back as fixed data and ask the model only to rewrite the sentence, with the numbers locked. Then the prose cannot drift away from the numbers.

## 7. After you lock the numbers, how would you verify the rewritten sentence still matches the final allocation?

I would not trust the prose. I would check it mechanically.

Every number and every campaign id in the sentence gets pulled out and compared with the final row. If the sentence mentions a number that is not in the row, the row fails and goes to review. That is a cheap string-level check, and it catches exactly the failure being described - the sentence carrying the old allocation.

It does not catch a sentence that is wrong without containing any numbers. For that I would keep the sentence short and template-shaped, so almost all the risk sits in the numbers, where the check can see it.

## 8. A number-matching check would miss a sentence with no numbers that still describes the old plan. Is that right?

Yes, that is right. A number check only sees numbers. A sentence like "I moved budget away from the retargeting campaign" has no number in it, so the check passes it even if that campaign is not in the final allocation.

The fix is to check names as well as numbers. Every campaign id or name mentioned in the sentence must appear in the final allocation. It is the same check, applied to text instead of digits.

What still slips through is a vague sentence - "I optimised the budget" - which has nothing to check at all. So I would require the sentence to name at least one campaign and one amount, which guarantees there is always something the check can catch.

## 9. What kinds of wrong statements would still get past a names-and-numbers check - for example a sentence claiming a result was confirmed when it was only pending?

All of them, basically. The check only proves the entities and numbers exist in the row. It says nothing about the claim around them.

So "confirmed" when the row says pending passes. So does "approved" for something only proposed, "spent" for something only allocated, a reversed comparison like "cheaper than" when it is dearer, a wrong cause like "because it was underperforming" when it was overperforming, or a plain negation - "did not fund" - which contains the right campaign and the right number.

The honest conclusion is that any free text always leaves a residue that no check can see. So the real fix is not to let the model write the sentence at all. Build it from a fixed template out of the final row's own fields - amount, campaign, status word taken from the status field. Then the prose cannot disagree with the data, because the data is its only input.

## 10. If the sentence is built from templates, who decides the wording when the case is more complicated, such as a pending secondary report after the cutoff date?

The model still decides the case, not the sentence. It outputs structured fields: the allocation, the status, and a reason code from a fixed list. Code then picks the template that matches those fields.

That example: status is pending, reason code is "secondary report after cutoff". That maps to one fixed sentence, and the wording is the same every time.

If no template matches the combination, the row fails loudly instead of being written badly.

## 11. What happens if a case comes in with a combination of codes that no template covers? Does the run fail, fall back to the model, or flag the row?

Flag the row, not the run. One uncovered case should not kill the other 499.

The row goes into a review file with its codes and its numbers already computed, and it is marked as not written. Everything else submits.

Falling back to the model is the one thing I would not do, because that is exactly where the unverified sentence comes back.

## 12. Your submission has no test for that path. Can you show a case that hits an uncovered combination and how the review file recorded it?

No. That path is not in the submission. It is a design being described now, not code that shipped, so there is no review file to show.

What the submission does test is what exists: the bounded loop, the batch runner, answer parsing, and a mock model server that runs the loop end to end with no API key.

If I built it again, that template path and its uncovered-combination test would be the first thing I wrote.

## 13. Which fields would the review file hold for a flagged row, and which of those already exist in the code today?

Planned fields: the row id, the codes that had no template, the final numbers, the record IDs it used, and a line saying why it was flagged.

What already exists today: the row id, the parsed answer row, and the numbers. They are all in `output.csv` already.

What does not exist: the status and reason code fields, the template key, the flag, and the review file itself. Those are all new.

## 14. How would you test that a flagged row is held back and not silently dropped?

Three checks. First, a count: submitted rows plus flagged rows must equal the input rows. If the sum is short, something was dropped.

Second, the flagged row still appears in the review file with its id and its numbers, so it moved, it did not vanish.

Third, a fixture row built to hit an uncovered combination: run it and assert the row is missing from the submission and present in review with the flag set.

## 15. Your code runs one model call per batch of four cases. Why batching, and what did you give up in answer quality?

I batched four cases per call because my free API key allows 500 requests a day per model. One call per row would have used the whole daily quota with no room for a retry. Four per call came to 158 calls.

What I gave up: attention per row, and isolation. Cases in one call can bleed into each other, so a record id from one case turns up in another, and one bad batch costs four rows instead of one.

I did find batching gave steadier answers than one row at a time, which is why I kept it at four instead of pushing higher.

## 16. What evidence did you have that four is the right size, and did you compare it against batch size one on the same cases?

No, I did not compare it against batch size one. Four was chosen for the quota, and the steadier answers were an observation from using it, not a measurement.

The evidence I actually have is the output: 496 of 500 passed the checks at size four. I never ran the same 500 at size one, so I cannot claim four is optimal. Only that it worked and stayed inside the daily limit.

A proper test would be the same fifty cases at sizes one, two, four and eight, counting failures and borrowed record ids.

## 17. Which qualitative fields did you check by hand, and how many rows did you read?

Mechanically, the numbers and the citations were checked on all 500. By hand I read the rows that failed or warned - 12 of them - plus the two failures that led to the prompt fixes.

I did not read all 500 rationales, and I did not score them, so there is no number for how good the prose was. The claim is only that the numbers and citations held.

That is the gap the template approach closes: if the sentence is built from the row, there is nothing left to read by hand.

## 18. Pick one row you read by hand: did the rationale ever cite a record that did not support the claim, and what did you do about it?

Yes, once. It was the batching failure - a record id that belonged to another case in the same batch, cited as if it supported this one.

The check caught it, because every cited id has to belong to that case. So the row failed instead of passing quietly.

It was treated as a prompt problem, not a one-off: the prompt now pins each case to its own records, and the affected rows were re-run.

## 19. Was that row marked as a fail in the evaluation report, or did it slip through as a pass?

It was caught, and it was marked as a fail in the report, not a pass. Those are the two fails: 496 pass, 2 warn, 2 fail.

So nothing slipped through the check. The weak part is that the check caught it only after the row was written, so the row still had to be re-run.

And the report recorded it as a failed answer, not as evidence that batching was unsafe. That is the thing to change: a borrowed citation should raise the batch-size question, not just fail one row.

## 20. Do you know why case 109 had a secondary value that differed from the recomputed one?

No, not specifically, and I will not guess at it.

The usual cause of that class of mismatch in the run is the window: the secondary rate computed over records that arrived after the request's cutoff, which changes the denominator. That is exactly why the check recomputes from the records visible at that cutoff rather than trusting the row.

## 21. Does your code currently exclude post-cutoff records from the secondary rate, or label them pending and keep them in the rate?

Honestly: there is no cutoff logic in the code. The cutoff rule lives in the task prompt and the dataset, not in the implementation, so nothing in the code mechanically excludes a post-cutoff record.

That is the weakness. It relies on the model following the instruction, and on a recomputation catching it afterwards.

If it had to be guaranteed, the filter would be a line of code before the model ever sees the record, not a sentence in the prompt.

## What to fix next, from this interview

1. A cutoff filter in code, before the model sees a record, instead of a prompt sentence.
2. Templates for the rationale, filled from the row's own fields, with a review file for uncovered combinations.
3. A batch-size experiment: the same fifty cases at 1, 2, 4 and 8, counting failures and borrowed record ids.
4. A count check in the batch runner: submitted plus flagged equals input, every run.
