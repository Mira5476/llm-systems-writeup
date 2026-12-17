# Assignment 7: RLAIF with GRPO

GRPO written from scratch to keep training the fine-tuned model from Assignment 5, with a Gemini judge as the reward: reinforcement learning from AI feedback.

## The idea

In Assignment 5, reference sentences said what a good answer looks like. Here the training signal doesn't use them. The model writes restaurant descriptions, a judge model grades each against a rubric I wrote, and the model is pushed toward what the judge rewards.

**GRPO** (group relative policy optimization) makes this practical:

- **Sample a group** of answers for each prompt and score them all.
- **Compare within the group:** an answer's advantage is how much better it scored than its group's average, normalized by the group's spread. That removes the need for a separate model to predict expected reward.
- **A KL penalty** keeps the model close to where it started, so it can't drift into strange text that happens to please the judge.

The risk is **reward hacking**. The model optimizes the judge's score, not actual quality, and the two can come apart.

## What I built

- GRPO: group sampling, group-normalized advantages and the KL-penalized loss
- A measurement of the judge's noise **before** training on it
- An independent check running alongside the judge's score: BLEU against the task's reference sentences, which the training never sees
- The diagnosis of the reward hacking, and a rewritten rubric

## Results and what they mean

| Measure | Result | Compared against |
|---|---|---|
| Judge scores that moved 2+ points when candidate order was reversed | 5% | — |
| Judge score during training | 8.64 → 9.96 out of 10 | BLEU stayed flat: 63.12 → 62.73 |
| Slot coverage of my rewritten rubric | 100% | — |

- **The judge is noisy.** 5% of its scores moved 2 or more points just from reversing the order of the candidates. That sets the floor for any gain worth believing.
- **Reward hacking happened.** The judge's score climbed almost to the maximum while BLEU didn't move. The model had learned the judge's tastes, not better writing. I traced it to two of them: the judge preferred attributes in a certain order, and it liked answers that copied the input's exact wording.
- **The fix was the rubric.** I rewrote it to check that every attribute is covered, which reached 100% slot coverage, so the reward measures what the task needs.

## What I took away

Optimize a proxy hard enough and it separates from the goal. Measure the reward model's noise first, and always watch an independent metric; the flat BLEU is what exposed the problem.

*Code is private under the course policy.*
