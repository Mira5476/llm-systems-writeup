# Assignment 6: LLM serving

KV caching, PagedAttention and a continuous-batching scheduler for serving GPT-2 XL.

## The idea

Serving a model means generating text for many users at once, quickly, on limited GPU memory. Three techniques attack three different waste points.

- **KV caching.** Each new token attends to every earlier token. Without a cache, the model recomputes the keys and values for all earlier tokens at every step, so the work grows with length. The cache stores them once and reuses them, so each step only computes the new token.
- **PagedAttention.** The cache needs memory, and reserving one contiguous block per request, sized for the longest possible output, wastes most of it. Paging splits the cache into small fixed-size blocks handed out as a request actually grows, the way an operating system pages memory. Less waste means more requests fit at once.
- **Continuous batching.** A fixed batch waits for its slowest request before any new one starts. Continuous batching schedules one generation step at a time, so a finished request leaves and a waiting one joins right away. Requests are admitted first come, first served, in one of two modes, safe or optimistic. When memory runs short, a request can be preempted and resumed later.

## What I built

- KV caching and PagedAttention for GPT-2 XL
- The continuous-batching scheduler, with admission, both modes and preemption
- 27 tests, including a check that batched outputs are identical to generating each request alone

## Results and what they mean

| Measure | Result | Compared against |
|---|---|---|
| Time per token at 800 tokens, with KV caching | 35 ms (5.6× faster) | 198 ms without caching |
| Share of reserved KV memory actually used, with paging | 99% | 64% without paging |
| Throughput, continuous batching at a 1 GB KV budget | 483 tokens/s (+39%) | 347 tokens/s |
| Mean latency, continuous batching | −27% | without continuous batching |
| Tests passed | 27 of 27 | — |

- **Caching** made generation 5.6× faster at 800 tokens, and the gap grows with length, since the uncached cost keeps rising.
- **Paging** raised the share of reserved memory actually in use from 64% to 99%, so the same memory holds more requests.
- **Continuous batching** turned that memory into 39% more throughput and 27% lower average latency.
- **Identical outputs** prove that batching changed only speed, never results.

## What I took away

Fast serving is mostly a memory-management problem: stop recomputing, stop over-reserving and keep the GPU full. Testing that outputs stay identical is what makes the speed numbers trustworthy.

*Code is private under the course policy.*
