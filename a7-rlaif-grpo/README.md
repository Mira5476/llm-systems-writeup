# Assignment 7: RLAIF with GRPO

GRPO written from scratch to train the fine-tuned GPT-2 medium model from Assignment 5 further, with a Gemini judge as the reward (RL from AI feedback).

## Results

| Measure | Result | Compared against |
|---|---|---|
| Judge scores that moved 2+ points when candidate order was reversed | 5% | — |
| Judge score during training | 8.64 → 9.96 out of 10 | BLEU stayed flat: 63.12 → 62.73 |
| Slot coverage of my rewritten rubric | 100% | — |

**Reward hacking.** The judge's score rose almost to the maximum while BLEU didn't move. I traced it to the judge's preferred attribute order and its taste for copying the input's exact wording, then wrote a rubric that reached 100% slot coverage.

## What I built

- GRPO: group sampling, group-normalized advantages and a KL-penalized loss
- A measurement of the judge's noise before training on it
- The reward-hacking diagnosis and the rewritten rubric

*Code is private under the course policy.*
