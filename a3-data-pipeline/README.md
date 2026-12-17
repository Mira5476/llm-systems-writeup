# Assignment 3: Data pipeline

A PySpark pipeline that turns raw Common Crawl into a clean training corpus, and data filters that make a small model learn more from the same budget.

## Results

| Measure | Result | Compared against |
|---|---|---|
| Pages processed | 116,771 (1.07 GB) | — |
| Output | 2.9M deduplicated lines in about 8 minutes | — |
| Wikipedia loss, 10.7M-parameter model | 1.50 nats/char | 1.83 trained on unfiltered data at the same 50M-character budget (−18%) |

The filtered result matched the course staff's reference result.

## What I built

- A 6-stage PySpark pipeline: tagging, chunking, normalization, quality features, SHA-256 deduplication and Parquet output
- Data filters, including a custom quality feature, tested at an identical training budget

*Code is private under the course policy.*
