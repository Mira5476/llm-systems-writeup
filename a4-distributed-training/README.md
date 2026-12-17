# Assignment 4: Distributed training

Data, tensor and pipeline parallelism written in PyTorch, then benchmarked in short timing runs on NCSA Delta A40 GPUs through Slurm.

## The idea

When a model is too slow or too large for one GPU, there are three basic ways to split the work. Each saves a different resource and costs a different amount of communication.

- **Data parallelism** copies the whole model to every GPU. Each GPU trains on different examples, and the GPUs average their gradients (an all-reduce) before each update. It's the simplest way to go faster, but every GPU must hold the full model. I overlapped the gradient all-reduce with the backward pass, so the GPUs send gradients for finished layers while still computing the rest, which hides much of the communication time.
- **Tensor parallelism** (Megatron-style) splits each layer's weight matrices across GPUs. No GPU holds a whole layer, so models too big for one GPU fit, but the GPUs must exchange activations inside every layer, for every example.
- **Pipeline parallelism** gives each GPU a slice of the layers and passes activations down the line. To keep every GPU busy, the batch is cut into microbatches. The **1F1B schedule** alternates one forward and one backward step per microbatch, so each GPU only holds a few microbatches' activations at a time instead of all of them.

## What I built

- All three: data parallelism with overlapped all-reduce, tensor parallelism and a 1F1B pipeline
- Benchmarks on Delta through Slurm, and a search over ways to combine them for larger models

## Results and what they mean

| Measure | Result | Compared against |
|---|---|---|
| Data-parallel throughput, 4 GPUs (838M-parameter model) | 41,501 tokens/s (3.58×) | 11,578 tokens/s on 1 GPU |
| Data sent between GPUs, tensor parallelism | 21.6× more | data parallelism |
| Activation memory with the 1F1B schedule | 3.3 GB (−77%) | 14.5 GB, as microbatches rose |
| Fastest layout, 4.04B-parameter model, 8 GPUs on 2 nodes | 6,289 tokens/s | other layouts tried |
| Largest model fit | 9.83B parameters at 39.4 GB peak per GPU | — |

- **Data parallelism** reached 3.58× on 4 GPUs. The gap from a perfect 4× is the communication that overlapping couldn't hide.
- **Tensor parallelism was slower** for this model. Counting the bytes each method sent between GPUs explained why: tensor parallelism sent 21.6× more. It pays off when a model doesn't fit, not when it already does.
- **1F1B cut activation memory 77%** by never holding all microbatches' activations at once.
- **Combining methods** across 8 GPUs on 2 nodes found the fastest layout for a 4.04B model and fit a 9.83B one.

## What I took away

Pick the parallelism by what's scarce: data parallelism when the model fits and you need speed, tensor and pipeline parallelism when it doesn't. To explain a speed result, count the bytes moved; communication is usually what limits scaling.

*Code is private under the course policy.*
