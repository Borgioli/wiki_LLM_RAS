---
type: concept
aliases: [LR Schedule, Warmup, Learning Rate Schedule]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 4
---
**Learning Rate Schedule** refers to adjusting the learning rate during training according to predetermined rules, typically **warmup + cosine decay**: first ramp up linearly to the peak over the first several steps, then decay along a cosine curve to near zero.

## Why It Matters
- Warmup prevents large gradients early in training from wrecking the freshly initialized weights; cosine decay enables small-step refinement in the later stage and improves convergence quality.
- When reproducing GPT-2 124M, [[Andrej Karpathy]] strictly copied the warmup+cosine recipe from the GPT-3 paper (including max/min LR and the number of warmup steps), which was one of the keys to a stable reproduction.
- Together with [[Gradient Accumulation|gradient accumulation]] and AdamW, it forms the standard optimization stack for modern LLM pretraining.

## vs.

- **vs. adaptive optimizers (Adam / AdamW)**: **Often mistaken for an either-or choice, but they are actually two orthogonal knobs.** Adam adjusts the **relative step size of each parameter** (normalized by the second moment of the gradient), while the schedule adjusts the **time course of the global step size**. So modern LLM pretraining turns on AdamW + warmup + cosine all at once; using Adam does not mean you can skip scheduling.
- **vs. [[Hyperparameter Tuning]]**: The peak LR, number of warmup steps, and final value in a schedule are themselves hyperparameters -- the schedule is the object being tuned, not a substitute for tuning. A common practice is to first sweep the order of magnitude of the peak LR, then fix the shape of the schedule.
- **vs. [[Critical Batch Size]]**: ⚠️ The two are coupled, and **both are listed by Tatsu as knobs you "absolutely must not cargo cult"**. Once the batch size changes, the optimal learning rate changes with it (common rules of thumb are square-root or linear scaling), so copying LLaMA's recipe onto a small dataset gets both of them wrong at the same time.

## Related
- [[Gradient Accumulation]]
- [[Hyperparameter Tuning]]
- [[Mixed Precision Training]]
- [[nanoGPT]]
- [[Critical Batch Size]]
- [[IsoFLOP Profiling]]
- [[Maximal Update Parametrization (muP)]]
- [[Mid-Training]]
- [[Muon]]
- [[WSD Learning Rate]]

## Appears in
- [[Lecture 10 - Reproducing GPT-2 124M]]
- [[QE Neural Networks - Week 2]] -- ECE/CS 559 Fall 2026: Training Deep Networks
