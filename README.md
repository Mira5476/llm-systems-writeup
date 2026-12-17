# LLM Systems from Scratch

Write-ups of the seven individual assignments in CSCI 5942 AI Engineering (graduate level, CU Boulder, Fall 2026). Across them I built and measured an LLM pipeline end to end: a transformer from scratch, evaluation, data, distributed training, fine-tuning, serving and RL from AI feedback.

**There is no code here.** The course doesn't allow publishing assignment solutions, so each page says what I built and what I measured, and nothing more.

| # | Assignment | The idea | Headline result |
|---|---|---|---|
| 1 | [Transformer from scratch](a1-transformer-from-scratch/) | Build the model, then measure how loss scales with size | The larger models were data-limited: ~8 tokens per parameter vs. Chinchilla's ~20 |
| 2 | [Evaluation](a2-evaluation/) | Measure models by loss and by an LLM judge, and measure the judge | Reordering the rubric alone moved grammar scores from 2.50 to 2.14, outside the 95% interval |
| 3 | [Data pipeline](a3-data-pipeline/) | At a fixed budget, better data makes a better model | Filtering cut loss 18% with the same model and budget |
| 4 | [Distributed training](a4-distributed-training/) | Split training across GPUs three ways and see what each costs | 3.58× throughput on 4 GPUs; a 9.83B-parameter model fit on 8 |
| 5 | [LoRA vs. full fine-tuning](a5-lora-vs-full-fine-tuning/) | Adapt a model with a small update instead of retraining it | LoRA matched full fine-tuning (BLEU 63.08 vs 63.12) training 6.2% of the weights |
| 6 | [LLM serving](a6-llm-serving/) | Serving is a memory problem: cache, page, keep the GPU full | 5.6× faster generation; 39% more throughput |
| 7 | [RLAIF with GRPO](a7-rlaif-grpo/) | Train with a judge as the reward, and catch it being gamed | Judge score 8.64 → 9.96 while BLEU stayed flat: reward hacking, diagnosed and fixed |

The assignments build on each other. The Assignment 1 model is evaluated in 2, trained on curated data in 3 and scaled out in 4. GPT-2 is fine-tuned in 5, served in 6 and trained further with AI feedback in 7.

**Tools:** Python, PyTorch, PySpark, Slurm on NCSA Delta (A40 GPUs), Gemini, Opik.

AI use on these assignments followed the course policy.
