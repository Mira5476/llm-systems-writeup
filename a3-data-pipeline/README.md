# Assignment 3: Data pipeline

A PySpark pipeline that turns raw Common Crawl into a clean training corpus, and data filters that let a small model learn more from the same training budget.

## The idea

With the model and the compute fixed, the data is the remaining lever. Raw web text is mostly boilerplate, duplicates, menus and junk. If the training budget is fixed at a number of characters, every character spent on junk is one not spent on useful text. So the question was: at an **identical budget**, how much better can a model get just by choosing what it reads?

## What I built

A 6-stage pipeline in PySpark. Spark fits because almost every step works on one document at a time and can run in parallel across cores; only deduplication needs to see the whole corpus at once.

1. **Tagging:** label each page's content so later stages can filter by it
2. **Chunking:** split pages into training-sized pieces
3. **Normalization:** make equivalent text identical (whitespace, quotes, characters)
4. **Quality features:** compute signals per chunk, including a custom quality feature of my own design
5. **Deduplication:** SHA-256 hashes of normalized lines, so repeated boilerplate is kept once. Normalizing first matters: it lets near-identical copies hash the same.
6. **Parquet output:** a columnar format that is fast to filter and read back for training

Then I designed filters on the quality features and trained the same 10.7M-parameter model on filtered and unfiltered data with the same 50M-character budget.

## Results and what they mean

| Measure | Result | Compared against |
|---|---|---|
| Pages processed | 116,771 (1.07 GB) | — |
| Pipeline output | 2.9M deduplicated lines in about 8 minutes | — |
| Wikipedia loss after training on filtered data | 1.50 nats/char | 1.83 on unfiltered data at the same budget (−18%) |

The filtered model's loss on Wikipedia, which was held out as the test, fell 18% with no change to the model or the compute. That matched the course staff's reference result.

## What I took away

Data curation is a training improvement in its own right. Deduplication and quality filtering are cheap compared with training, and they decide what the model's fixed budget is spent on.

*Code is private under the course policy.*
