# Assignment 1: Transformer from scratch

A decoder-only transformer written in PyTorch with no other model libraries, trained on Shakespeare at the character level, plus a small scaling study.

## Results

| Measure | Result | Compared against |
|---|---|---|
| Model sizes trained | 4, from 0.1M to 10.7M parameters | — |
| Training data per model | 82M characters | — |
| Tokens per parameter at the larger sizes | about 8 | Chinchilla's compute-optimal ~20 |

A saturating scaling law fit to the four runs showed the larger models were data-limited: at about 8 tokens per parameter, they had less data than the Chinchilla rule of thumb (~20) calls for.

## What I built

- The model: attention with a causal mask, MLP and pre-norm blocks
- Training on character-level Shakespeare at four sizes
- The scaling-law fit and its reading

Later assignments (evaluation, fine-tuning and RLAIF) build on this model.

*Code is private under the course policy.*
