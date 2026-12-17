# Assignment 6: LLM serving

KV caching, PagedAttention and a continuous-batching scheduler for serving GPT-2 XL.

## Results

| Measure | Result | Compared against |
|---|---|---|
| Time per token at 800 tokens, with KV caching | 35 ms (5.6× faster) | 198 ms without caching |
| Share of reserved KV memory actually used, with paging | 99% | 64% without paging |
| Throughput, continuous batching at a 1 GB KV budget | 483 tokens/s (+39%) | 347 tokens/s |
| Mean latency, continuous batching | −27% | without continuous batching |
| Tests passed | 27 of 27 | — |

The tests include outputs identical to generating each request alone, so batching changed speed, not results.

## What I built

- KV caching and PagedAttention
- A continuous-batching scheduler with first-come-first-served admission, safe and optimistic modes, and preemption

*Code is private under the course policy.*
