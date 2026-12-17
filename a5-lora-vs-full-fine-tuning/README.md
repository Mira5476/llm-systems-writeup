# Assignment 5: LoRA vs. full fine-tuning

GPT-2 medium adapted to the E2E restaurant-description task two ways, full fine-tuning and LoRA, with the cost and side effects of each measured.

## Results

| Measure | LoRA, rank 64 | Full fine-tuning |
|---|---|---|
| BLEU | 63.08 | 63.12 (untuned: 9.37) |
| Weights trained | 6.2% | 100% |
| Peak GPU memory | 5.7 GB (−43%) | 9.9 GB |
| Training speed | 2.3× faster | 1× |
| Forgetting of general text (FineWeb loss change) | +0.14 | +0.77 |

LoRA matched full fine-tuning on the task while forgetting about a fifth as much general text.

## What I built

- LoRA adapters and a supervised fine-tuning loss mask for GPT-2 medium
- The comparison of quality, memory, speed and forgetting

The fine-tuned model is the starting point for Assignment 7.

*Code is private under the course policy.*
