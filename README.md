# LLM Systems from Scratch

Write-ups of the seven individual assignments in CSCI 5942 AI Engineering (graduate level, CU Boulder, Fall 2026). Across them I built and measured an LLM pipeline end to end: a transformer from scratch, evaluation, data, distributed training, fine-tuning, serving and RL from AI feedback.

**There is no code here.** The course doesn't allow publishing assignment solutions, so each page says what I built and what I measured, and nothing more.

| # | Assignment | Headline result |
|---|---|---|
| 1 | [Transformer from scratch](a1-transformer-from-scratch/) | Trained 4 sizes (0.1M–10.7M parameters); a scaling-law fit showed the larger models were data-limited |
| 2 | [Evaluation](a2-evaluation/) | Reordering a judge's rubric criteria alone moved grammar scores from 2.50 to 2.14, outside the 95% interval |
| 3 | [Data pipeline](a3-data-pipeline/) | 116,771 Common Crawl pages into 2.9M deduplicated lines in about 8 minutes; filters cut loss 18% |
| 4 | [Distributed training](a4-distributed-training/) | 3.58× single-GPU throughput on 4 GPUs; fit a 9.83B-parameter model on 8 GPUs |
| 5 | [LoRA vs. full fine-tuning](a5-lora-vs-full-fine-tuning/) | LoRA matched full fine-tuning on BLEU (63.08 vs 63.12) training 6.2% of the weights |
| 6 | [LLM serving](a6-llm-serving/) | 5.6× faster generation with KV caching; 39% more throughput with continuous batching |
| 7 | [RLAIF with GRPO](a7-rlaif-grpo/) | Caught reward hacking: the judge's score rose from 8.64 to 9.96 while BLEU stayed flat |

**Tools:** Python, PyTorch, PySpark, Slurm on NCSA Delta (A40 GPUs), Gemini, Opik.

AI use on these assignments followed the course policy.
