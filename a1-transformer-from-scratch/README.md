# Assignment 1: Transformer from scratch

A decoder-only transformer written in plain PyTorch, trained on Shakespeare one character at a time, followed by a small study of how its loss scales with size.

## The idea

A language model learns one thing: predict the next token from the ones before it. A decoder-only transformer does this with stacked blocks of **self-attention**, where each position looks back at earlier positions and decides which matter, and an **MLP**, which transforms what attention gathered. Two details make it work:

- **A causal mask** stops each position from seeing the future. Without it, the model could read the answer during training and would learn nothing usable for generation.
- **Pre-norm blocks** normalize the input to each sub-layer, not its output. That keeps the signal well-scaled through a deep stack, so training stays stable without careful tuning.

Training at the character level keeps the vocabulary tiny (65 symbols), so the experiment is about the model, not the tokenizer.

## What I built

- The model itself: attention with a causal mask, the MLP and pre-norm blocks
- Training runs at four sizes, from 0.1M to 10.7M parameters, each on 82M characters
- A scaling study: a saturating curve fit to loss against model size

## Results and what they mean

| Measure | Result | Compared against |
|---|---|---|
| Model sizes trained | 0.1M to 10.7M parameters | — |
| Training characters per model | 82M | — |
| Tokens per parameter at the larger sizes | about 8 | Chinchilla's compute-optimal ~20 |

Loss falls as models grow, but the curve flattens. The fit showed the larger models were **data-limited**: they saw about 8 tokens per parameter, well short of the ~20 the Chinchilla study found compute-optimal. A bigger model can only use its extra capacity if it sees enough data to fill it; past that point, the budget is better spent on more data than on more parameters.

## What I took away

Scaling is a trade-off between parameters and data, not a rule that bigger is better. Measuring where a curve bends tells you which one is the bottleneck. This model was the base for the evaluation, fine-tuning and RLAIF assignments that followed.

*Code is private under the course policy.*
