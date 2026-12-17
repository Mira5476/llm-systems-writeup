# Assignment 4: Distributed training

Data, tensor and pipeline parallelism written in PyTorch, benchmarked in short timing runs on NCSA Delta A40 GPUs through Slurm.

## Results

| Measure | Result | Compared against |
|---|---|---|
| Data-parallel throughput, 4 GPUs (838M-parameter model) | 41,501 tokens/s (3.58×) | 11,578 tokens/s on 1 GPU |
| Data sent between GPUs, tensor parallelism | 21.6× more | data parallelism |
| Activation memory with the 1F1B schedule | 3.3 GB (−77%) | 14.5 GB, as microbatches rose |
| Fastest layout, 4.04B-parameter model, 8 GPUs on 2 nodes | 6,289 tokens/s | other layouts tried |
| Largest model fit | 9.83B parameters at 39.4 GB peak per GPU | — |

Tensor parallelism was slower than data parallelism here, and counting the bytes sent between GPUs explained why: it sent 21.6× more data.

## What I built

- Data parallelism with overlapped gradient all-reduce
- Megatron-style tensor parallelism
- A 1F1B pipeline schedule
- The benchmarks and the layout search on Delta

*Code is private under the course policy.*
