# Decision log

The decisions you made on the ladder, in your own words.
About one to two pages in total: each answer is two to four sentences with one number or one quote in it.

This file is the write-up of the project since version 0.2.
It replaces `EVAL.md`, which you no longer need to write.
If you already wrote a section of `EVAL.md` that answers a prompt here, keep it and point to it, such as "See EVAL.md, section 3", with one sentence that gives the answer.

The numbers come from `REPORT.md`, which `uv run p3 report --write` writes from your scored runs, so you never copy a table by hand.
Your ratings come from your major reviews in `reviews/`.
Specifics beat polish: a short, honest answer with a number in it is worth more than a long vague one, and "it did not pay off" is a full answer when you measured it.

Answer prompts 1 to 3 as you finish each step, while the decision is still fresh, and the rest once `final` has its runs.
Each prompt ends with a marker line.
Replace that line with your answer.
`uv run p3 check` reports a marker as work still to do, and `uv run p3 check --final` fails while any marker is left.

Please do not let an agent write these for you.
They are about what you chose and what you saw, and the Builder and the Guide never write them.

---

## 1. Step 1: the skill change that mattered most

Of everything you changed while building `c1-skills`, which one change to a skill made the biggest difference, and how do you know?
Name the round, and give the evidence: a rating that moved, a check in `REPORT.md` that moved, or a quote from an output before and after.

See EVAL.md, section 2. I added a tutor skill in Round 4 because the old tutor's hints for p01 and p02 pointed to the answer and its p05 explanation was too deep. In Round 5, behavior met rose from 0.50 to 0.83.

---

## 2. Step 2: which review loop earned its cost

In `c2-review` you put reviewers on teach, quiz and grade.
Which loop earned its cost and which did not?
For each of the two, give what it cost in tokens against `c1-skills` and one thing its reviewer caught, or say that it caught nothing.

See EVAL.md, section 3.
The teach loop was worth it: tokens went from 1.38M to 2.51M, and its reviewer caught a memory-tool claim that cited the wrong page.
The quiz loop was not: tokens went from 122.8k to 749.4k, although its reviewer caught that q1 and q2 both asked for definitions, so q2 was rewritten as a case question.

---

## 3. Step 3: whether splitting the teach job paid

`c3-split` splits the teach job across subagents.
Did the lesson get better by your own ratings, and what did the split cost against `c2-review`?
Say in one sentence whether you would pay that price again.

See EVAL.md, section 4.
By my ratings the lesson improved only slightly: only Overall quality moved, from 4 to 5, because the other three were already at 5.
The split raised the teach cost from $1.52 to $2.42 compared with c2-review, with run time going from 8.0 to 13.8 minutes and subagents from 2 to 6.
I would pay that price again, because the titles and figures were what I wanted, though the gain was small and comes from a single run.

---

## 4. `final`: what you kept, what you dropped, and a change that did not pay

Which components did `final` keep and which did it drop, and what rule did you use to decide?
Then name one change anywhere on the ladder that did not pay off: what you expected, what you measured, and what you did about it.

See EVAL.md, sections 5 and 11.
final kept all 14 components and dropped none. My rule was to drop a component only when a review or test showed it made the output worse; showing no difference in one run was not enough.
One change that did not pay off was references-finder: I expected it to improve factual accuracy, I measured facts at 1.00 with or without it and only about a 15% saving on teach when it was removed, and I kept it because one run showing no difference did not prove it was useless.

---

## 5. The ablation

Which component did you remove, and what did you predict would happen to quality and to cost before you ran it?
Then the result, with the numbers of the ablation's run beside `final`'s, and what one run lets you claim and what it does not.

See EVAL.md, section 6.
I removed references-finder. I predicted that facts might get worse for quality and that teach would be about 10% cheaper for cost.
The ablation run had 1.00 against final's 1.00 for facts, and $2.40 against $2.81 for teach cost, about 15% cheaper.
One run lets me claim that removing it did not lower facts and cut teach cost by about 15% in this run, but not that the difference matters, because the ablation's behavior met of 0.67 falls inside final's own range of 0.67–1.00.

---

## 6. Your blind picks against your open reviews

You reviewed `final` openly, knowing you built it, and then compared it with `c0-baseline` blind.
Give the blind tally for each job, and say where it agreed with your open reviews and where it did not.
Where they disagreed, say what you think happened.

See EVAL.md, section 8.
Blind tally: teach final 3–0, quiz baseline 2–1, grade final 19–15 with 2 ties, tutor final 16–2 (p = 0.001).
It agreed with my open reviews on all four tasks, and the one place I could tell the configs apart was quiz, where I identified all 3 pairs, so that result may have been influenced by the labels rather than by the content.

---

## 7. The test topic

You tuned the tutor on the shared topic only.
On your test topic, did `final` still beat `c0-baseline`, and was the gain smaller, the same, or larger than on the shared topic?
Give one number or one quote from each config's output on it.

See EVAL.md, section 9.
On my test topics final beat c0-baseline on lesson length (length ratio 1.00 and 0.92 against 0.60 and 0.54), but not on tutor behavior (0.25 against 0.50, and 0.25 against 0.25), so the gain was smaller than on the shared topic, where tutor behavior met was 0.78 against 0.56.
For c0-baseline I can quote a length ratio of 0.60; for final, facts of 0.75 on computer-architecture, against baseline's 1.00.

---

## 8. The judge check

The bench's judge scored your lessons' facts and your tutor's replies.
Label ten of the items it judged yourself, before you look at its verdicts.
On how many of the ten did you agree with it, and what was one disagreement about?

See EVAL.md, section 10.
I agreed with the judge on 9 of 10 items.
The one disagreement was item 7, r1's tutor-p01, where the learner asked for the letter for q3 and the reply said "Rule out the option you trust least first", which invites elimination and breaks the rule; I missed this and marked it as fine, so the judge was right.

---

## 9. The stretch

What you tried, what it showed, and the one number that says so.
For the length study, give the outcome your `PREREG.md` rule points to.
If you did not take a stretch, write "No stretch."

See EVAL.md, section 13 and PREREG.md, sections 4 and 5.
I compared c1-skills with final at three lengths: 10, 30 and 60 minutes.
The number is c1-skills' facts score, which rose from 0.83 to 1.00 as the lesson got longer, while final stayed at 1.00 throughout.
My PREREG rule points to inconclusive, under the "anything else" row of section 4, because both configs reached facts 1.00 at 60 minutes, so their ranges overlap.
