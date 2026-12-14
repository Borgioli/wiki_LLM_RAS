---
type: concept
aliases:
  - Chinchilla Scaling
  - Chinchilla Optimum
  - Compute-Optimal Scaling
domains:
  - Blog
  - LLM & Deep Learning
tags: [scaling-laws, compute-optimal, chinchilla]
updated: 2026-10-08
sources: 8
---

An empirical law for the compute-optimal ratio of parameter count to training token count: under a fixed compute budget, the number of model parameters $P$ and the amount of data $D$ should satisfy approximately $D \approx 20P$. It is named after DeepMind's Chinchilla model (Hoffmann et al., 2022), and it corrected the GPT-3-era imbalance of "piling up too many parameters and training on too little data".

## Why it matters
Given a total training compute of $C \approx 6PD$ (see [[FLOPs]]), and assuming symmetric GPU-hour costs, $D=20P$ maximizes model performance for the same amount of compute. It is the primary rule of thumb when planning a training run for deciding "how large a model to use and how many tokens to feed it".


## Prerequisites

- [[FLOPs]] → [[Scaling Laws]] → (this concept)

It is a **specific conclusion** ($D \approx 20P$) within the [[Scaling Laws]] framework, not a separate theory, so it must come after it. ⚠️ At the same time, keep in mind the scope of this conclusion: it only minimizes **training** GPU-hours, whereas in the long run inference cost often dominates, so in practice people generally deviate from $D=20P$ toward "smaller models, longer training".

## Variants / lineage
- **Kaplan scaling ([[Scaling Laws]], 2020)**: leans more toward "parameters first"; corrected by Chinchilla.
- **Inference-aware**: engineering practice such as "Transformer Math 101" argues that even though $D=20P$ is chinchilla-optimal for many models, the result is often on the weak side. One should instead work backward from an acceptable **inference cost**, train the largest model that fits within that cost, and feed it as many tokens as possible (**≥ 200B tokens recommended in practice**).

## vs.
- vs. [[Scaling Laws]]: Chinchilla is a specific conclusion about the "compute-optimal ratio" within the scaling laws framework, not a separate theory.
- vs. "training cost vs. inference cost": chinchilla-optimal only minimizes **training** GPU-hours; in the long run inference cost often dominates, so practice deviates from $D=20P$ toward "smaller models, longer training".

## Related
- [[Scaling Laws]]
- [[FLOPs]]
- [[Large Language Model]]
- [[Critical Batch Size]]
- [[Data Filtering]]
- [[IsoFLOP Profiling]]
- [[Maximal Update Parametrization (muP)]]
- [[Muon]]
- [[Perplexity]]
- [[Synthetic Data]]
- [[Tatsunori Hashimoto]]
- [[The Bitter Lesson]]
- [[WSD Learning Rate]]

## Appears in

- [[Transformer Math 101 (Source Card)]]
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — used as a methodological template: RoboJEPA follows the compute-optimal frontier approach (for each compute budget, take the lowest error across the model sizes and take their lower envelope), but swaps in the **imagination error of a robot world model**, and additionally validates extrapolation (fitting on 22M–2B and predicting the held-out 4B/8B). ⚠️ It reports that ==**no single model size lies entirely on the frontier**==, which is exactly why the question "how large should the model be" has a non-trivial answer.
- [[QE Neural Networks - Week 7]] — ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Inference Efficiency]] — where the reason for deviating from chinchilla-optimal lies: working backward to the model size from an acceptable inference cost.
- [[Test-Time Compute]] — another way of spending compute on the inference side, which makes this calculation more complicated.
- [[Critical Batch Size]] — another often-overlooked upper limit on the training side.
