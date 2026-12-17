# Assignment 5: LoRA vs. full fine-tuning

GPT-2 medium adapted to a new task two ways, full fine-tuning and LoRA, with the quality, cost and side effects of each measured.

## The idea

The task (E2E NLG) is to turn a list of restaurant attributes, such as name, food and price range, into a fluent sentence. Out of the box, GPT-2 can't do it (BLEU 9.37).

- **Full fine-tuning** updates every weight. It works, but it needs memory for gradients and optimizer state on all 355M weights, and it can overwrite what the model knew before.
- **LoRA** freezes the pretrained weights and learns a small low-rank update beside them. The bet is that adapting to one narrow task needs only a low-dimensional change, so a small number of new weights can capture it.

Both used a **loss mask**: the model is graded only on the sentence it writes, not on the attribute list it's given. Otherwise part of the training signal would go into learning to repeat the prompt.

## What I built

- LoRA adapters and the fine-tuning loss mask for GPT-2 medium
- A head-to-head comparison: quality (BLEU), memory, speed and forgetting of general text

## Results and what they mean

| Measure | LoRA, rank 64 | Full fine-tuning |
|---|---|---|
| BLEU | 63.08 | 63.12 (untuned: 9.37) |
| Weights trained | 6.2% | 100% |
| Peak GPU memory | 5.7 GB (−43%) | 9.9 GB |
| Training speed | 2.3× faster | 1× |
| Forgetting: change in loss on general web text (FineWeb) | +0.14 | +0.77 |

LoRA matched full fine-tuning on the task while training 6.2% of the weights. It used less memory and trained faster because there are far fewer gradients and optimizer states to keep. It also **forgot about a fifth as much** general text, because the original weights never change.

## What I took away

For a narrow task, almost all of the gain is available through a small, cheap update, and keeping the base model frozen protects what it already knew. This fine-tuned model was the starting point for Assignment 7.

*Code is private under the course policy.*
