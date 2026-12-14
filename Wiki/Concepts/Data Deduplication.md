---
type: concept
aliases: [Data Deduplication, Dedup, Deduplication]
domains: [LLM & Deep Learning]
tags: [concept, data-pipeline, deduplication, minhash, lsh]
updated: 2026-08-03
sources: 1
---

**Data Deduplication** is the step in the pretraining data pipeline that immediately follows [[Data Filtering]]: find exactly duplicated and near-duplicated content within a corpus (and **across datasets**), then delete it or keep only one copy.

## Why It Matters

Three reasons, in increasing order of importance:

1. **Training efficiency** -- shrink the dataset without losing information, so that FLOPs are no longer wasted on repeated tokens;
2. **Resistance to memorization** -- content copied many times is more likely to be memorized verbatim, which is both a copyright risk and a privacy risk (Lee+ 2021 *Deduplicating Training Data Makes Language Models Better* is the foundational paper; see [[Fair Use]]);
3. **decontamination** -- Percy calls it *arguably even more important*: ensuring that the test set is not in the training set.

**Counterfactual**: the web is far more repetitive than intuition suggests, and not deduplicating means paying for an illusion. In C4, a product description "by combining fantastic ideas..." appeared **61,036 times** (with only small edits, such as someone replacing "Canada" with "USA"); mirror sites exist precisely to mirror; a GitHub fork that changes a few files is still 99% identical; the MIT license paragraph appears countless times on the web. Even more insidious is the **cross-dataset** layer: [[Common Crawl]] already contains Wikipedia, so explicitly concatenating another copy of Wikipedia is a silent leak -- and [[Benchmark Contamination]] thus degrades from "the test set got mixed into the training set" to "you have no idea what you mixed in". Percy's assessment is that this step is often not done, but should be.


## Prerequisites

- [[Tokenization]] → [[Scaling Laws]] → (this concept)

[[Scaling Laws]] is the more important of the prerequisites: the three reasons for deduplication (saving FLOPs, resisting memorization, decontamination) **only hold within the framework where "data quantity is a variable that can be optimized"**. Without knowing that $D$ and $P$ must be balanced, duplicated data looks like nothing more than harmless redundancy.

The order of magnitude is worth remembering: a product description in C4 appeared **61,036 times**.

## Design Space and Algorithms

**Three axes** (the most concise matrix in this lecture): item granularity (sentence / paragraph / document) × match method (exact / shared subitems / **proportion** of shared subitems) × action (remove all / keep one). Different combinations are different precision-recall trade-offs -- C4 chose "three-sentence span + exact match + keep one", and the cost is stated in the warning in the trace: **after three sentences are ripped out of the middle of a document, what remains may no longer be coherent**.

**Why specialized algorithms are needed**: filtering judges item by item, which is naturally parallel and runs in linear time; dedup is a comparison **between items**, and a naive $O(n^2)$ implementation is a dead end at web scale. The whole algorithms section answers one question -- how to use hashing to compress $O(n^2)$ into $O(n)$.

- **MinHash is the "anti-type" of the hash family**: an ordinary hash does its utmost to **avoid** collisions, whereas MinHash precisely **controls** them -- $\Pr[h(A) = h(B)] = \mathrm{Jaccard}(A, B)$, which turns set similarity directly into a collision rate.
- **LSH bends the diagonal line into an S-curve**: $b$ bands × $r$ hashes per band, AND within a band and OR across bands, so that the collision probability responds to similarity like a phase transition, with the transition point $\approx (1/b)^{1/r}$. **MinHash LSH** is the community's current default near-duplicate scheme (used by LLaMA / RedPajama / SlimPajama / RefinedWeb / FineWeb / Dolma).

## vs.

- **vs. [[Data Filtering]]**: a filter is "given a target T and raw data R, find the subset of R that **resembles T**", and scoring item by item is enough; dedup does not care at all whether content is good or bad, only **whether items are near-identical to one another**. The two have different algorithmic structures (parallel vs. requiring dimensionality reduction by hashing), and neither can replace the other in the pipeline.
- **vs. [[Benchmark Contamination]]**: dedup is one countermeasure (hashing the test set out of the training set), but its coverage is incomplete -- contamination is often not verbatim repetition; instead the problems are derived from old repos, or are merely rewrites from the same source.
- **vs. [[Data Mixing]]**: dedup decides "which tokens remain", while mixing decides "in what proportions each source is sampled". The two constrain each other -- after deduplication cuts down a high-quality source, a naive fixed ratio will cause it to be quietly epoched many times.
- **exact vs. near duplicate**: exact dedup (ordinary hashing + bucketing) has clear semantics and high precision, but completely fails to catch near-duplicates; yet the real trouble on the web is precisely near-duplicates, so another layer of MinHash + LSH must be added on top.

## Related

- [[Data Filtering]] · [[Data Mixing]] -- the steps before and after in the same pipeline
- [[Benchmark Contamination]] -- the third (and most important) reason for dedup
- [[Common Crawl]] -- the main source of cross-dataset redundancy
- [[Fair Use]] -- the interface between memorization and copyright risk
- [[FLOPs]] -- the unit of measurement for the first reason
- [[Percy Liang]] · [[Large Language Model]] · [[LLaMA]]
- [[Embedding]]

## Appears in

- [[CS336 L14 - Data Filtering, Deduplication, and Mixing]]

## Next

- [[Benchmark Contamination]] -- the most critical of the three reasons; [[Common Crawl]] already contains Wikipedia, and explicitly concatenating another copy is a silent leak.
- [[Embedding]] -- the technical foundation of the semantic deduplication layer: exact matching cannot catch paraphrases.
- [[Fair Use]] -- the other side of resisting memorization is copyright and privacy risk.
