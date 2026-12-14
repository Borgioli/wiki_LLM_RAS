---
type: concept
aliases: [Data Mixing, Data Mix Ratio, Data Mixture, Mixture Proportions]
domains: [LLM & Deep Learning]
tags: [concept, data-pipeline, pretraining, epoching, optimization]
updated: 2026-08-03
sources: 1
---
**Data Mixing** means defining a distribution $p(s)$ over data sources (e.g. `{Wikipedia: 0.3, CC: 0.5, GitHub: 0.2}`) and sampling training sequences according to it. An engineering detail: **each sequence usually comes from only one mixture component, but a batch should mix multiple components** -- this reduces variance.

## Why It Matters

It is the last step of the data pipeline (transformation → [[Data Filtering]] → [[Data Deduplication]] → mixing), and also the step where it is easiest to **fail silently**.

**Counterfactual (Percy's classic numerical example)**: two sources, 10T of low quality + 10B of high quality, naive `{low: 0.5, high: 0.5}`, training on 1T tokens --

```
low  epochs = 0.5 × 1e12 / 1e13 = 0.05   # only 5% of the low-quality data gets scanned
high epochs = 0.5 × 1e12 / 1e10 = 50     # high-quality data is epoched 50 times
```

In the best case this wastes compute; in the worst case it causes [[Overfitting]]. And the point Percy stresses is not that "50 is too large", it is that **this 50 is not something you chose, it is something you did not notice** -- if you look only at the mixture distribution and not at source sizes, you will quietly end up training for 50 epochs. In his own words: **"some big model train runs have kind of messed this up"**.

This gives the one-sentence backbone of the concept: **setting the mixture purely by quality is wrong, and setting it purely by size is also wrong; you must consider size + quality + total number of training tokens together.** The other half of the rationale is diversity -- literature / code / papers are not comparable with one another; you cannot say "this paper is of higher quality than this piece of code"; put everything into papers, and the model will collapse on non-paper tasks.

## Variants / Lineage

**Three baselines**: **vibes** (set by hand on intuition, labeled "quite common" right on the slide -- recent papers also often start from some method and then tweak the results) / **uniform** $p(s)\propto 1$ / **proportional** $p(s)\propto \mathrm{num\_tokens}(s)$.

**Two systematic methods**:
- **UniMax** (Chung+ 2023): set a **hard cap on the token budget** $C$ for each source, and push $p(s)$ down whenever $p(s)$ times the total number of tokens exceeds $C$. It was originally designed for multilingual models -- low-resource languages sampled proportionally are bound to be over-epoched.
- **RegMix / Omix (regression-based)**: at small scale, sample $K$ mixtures ($K$ on the same order of magnitude as the number of domains) and train a proxy model on each → fit a regression $f(p)\to \text{loss}$ → $p^\star=\arg\min_p f(p)$ → scale up to large scale. It bets on two "prayers": ① the regression is still accurate **at the minimum** (optimization pushes $p$ toward the extremes, where training points are sparse, so extrapolation may fail); ② the optimal mixture transfers across scales (the 10T+10B example above shows that this is **blatantly wrong** along the epoch dimension -- upweighting the high-quality data is optimal at small scale where it is not epoched, but the same mixture overfits at large scale).
- **Simulated epoching** addresses precisely prayer ②: downsample each source proportionally, so that the epoch signal is already visible at small scale -- without downsampling, the small-scale search finds `{low: 0.1, high: 0.9}`; after downsampling it finds `{low: 0.7, high: 0.3}`, and only the latter can be transferred directly. Percy states explicitly that this is the **mixture version of [[Maximal Update Parametrization (muP)]]**: the same idea of "making hyperparameters transfer across scales", applied to a different object.

**The current SOTA at the finest granularity** (Nemotron / OLMo): first bucket [[Common Crawl]] by **domain** (AI2's web organizer groups by topic), then grade along the **quality** axis, yielding a two-dimensional grid in which **each cell is a mixing component** -- data mixing is thereby pushed down from the dataset level to the web-subset level.

## vs.

- **vs. [[Data Filtering]]**: filtering selects a subset **within a single source** ("find the part of R that looks like T"), whereas mixing sets weights **between sources**. The two share the same shape of trap -- both the optimal strength and the optimal ratio depend on the total training budget, so **you cannot fix the threshold first and then the token count; it has to be the other way around**.
- **vs. [[Data Deduplication]]**: dedup removes **repetition** (one product description appears 61,036 times in C4), while mixing adjusts **proportions**; only after dedup are the true token counts of each source trustworthy, and only then can the mixing be computed correctly.
- **vs. the "data mixing law" in [[Scaling Laws]]**: CS336 L09 points out that industry does not use it much -- since changing the mixture only shifts the intercept and not the slope, "picking the best mix at small scale and scaling it up directly" is enough. This is exactly why simulated epoching wants to make "picking at small scale" reliable.
- **vs. using a downstream eval as the optimization objective**: if you take only the code eval as the target, the regressor will of course upweight code data, and then the large-scale model will collapse on poetry. Ironically, vibes / uniform / proportional do **not** have this problem -- because they never looked at downstream evals at all. Meta-lesson: "be careful when you optimize; you may be optimizing the wrong objective."

## Related

- [[Data Filtering]] · [[Data Deduplication]] · [[Common Crawl]] · [[Synthetic Data]]
- [[Scaling Laws]] · [[Maximal Update Parametrization (muP)]] · [[Overfitting]]
- [[Mid-Training]] -- data mix ratios in the decay phase likewise rely on trial and error + cheap ablations
- [[Percy Liang]] -- lecturer for the CS336 data unit
- [[Large Language Model]]

## Appears in

- [[CS336 L14 - Data Filtering, Deduplication, and Mixing]]
