# Assignment 2: Evaluation

Two ways of measuring a language model, loss and an LLM judge, and a test of how far the judge itself can be trusted.

## The idea

There's no single number for "how good is this model," so I measured it two ways and checked how they disagree.

- **Teacher-forced loss** feeds the model real text and measures how surprised it is by each next character. It's objective and cheap, but it says nothing about whether the output reads well.
- **An LLM judge** reads generated text and grades it against a rubric (grammar, coherence, style). That is closer to what a reader cares about, but the judge is itself a model, with noise and biases.

A judge is a measuring instrument, so before trusting its verdicts you have to measure its error.

## What I built

- **Loss on 4 corpora** (Shakespeare, children's stories, Wikipedia and Python code). It showed the expected domain gap: models trained on Shakespeare do far worse on Python code, the corpus least like their training data.
- **A Gemini judge with 95% intervals** over repeated generations, so a difference between models counts only if it is bigger than the judge's own spread.
- **Pairwise comparisons in both orders.** Judges tend to favor whichever answer comes first or second. Running each pair both ways exposes that position bias and cancels it out of the result.
- **A perturbation test.** I reordered and reworded the rubric without changing what it asks, then graded again.
- **Opik tracing** of every judge call (650 traces), so any score can be traced back to the exact prompt and response.

## Results and what they mean

| Measure | Result | Compared against |
|---|---|---|
| Corpora scored by teacher-forced loss | 4 | — |
| Judge traces logged in Opik | 650 | — |
| Grammar score after reordering the rubric's criteria | 2.14 | 2.50 with the original order: outside the 95% interval |

Reordering the rubric's criteria, and changing nothing about the text being graded, moved grammar scores from 2.50 to 2.14, outside the 95% interval. Some conclusions from the first rubric didn't survive the paraphrase. The judge's score depends partly on how the question is laid out, not only on the answer.

## What I took away

Before comparing two models with a judge, measure how much the judge moves when nothing real changes. A difference smaller than that is noise. I used this directly in Assignment 7, where I measured the judge's noise before training against it.

*Code is private under the course policy.*
