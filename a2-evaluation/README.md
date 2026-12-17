# Assignment 2: Evaluation

An evaluation workflow for the Assignment 1 models: loss on held-out text, an LLM judge with confidence intervals, and a test of how much the judge's own setup moves its scores.

## Results

| Measure | Result | Compared against |
|---|---|---|
| Corpora scored by teacher-forced loss | 4 | — |
| Judge traces logged in Opik | 650 | — |
| Grammar score after reordering the rubric's criteria | 2.14 | 2.50 with the original order, outside the 95% interval |

Reordering the rubric's criteria, and changing nothing else, moved the judge's grammar scores from 2.50 to 2.14. That shift is larger than the 95% interval, so the rubric's layout is a real source of error in the judge.

## What I built

- Teacher-forced loss on 4 corpora
- A Gemini judge with 95% intervals, and pairwise comparisons run in both orders
- Tracing of every judge call in Opik (650 traces)
- The rubric perturbation test

*Code is private under the course policy.*
