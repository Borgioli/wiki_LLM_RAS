---
type: concept
aliases:
  - Numerical Stability
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - ML-engineering
  - numerics
updated: 2026-10-25
sources: 5
---

A collection of techniques for preventing numerical overflow, underflow, or loss of precision in floating-point arithmetic. It is a medium-frequency topic in ML coding interviews, with related questions at companies such as [[Anthropic]] and [[Google DeepMind]].

## Why It Matters

Exponential operations are everywhere in neural network training and inference (softmax, cross-entropy, attention). The maximum value of IEEE 754 float32 is about 3.4×10³⁸, so $e^{89}$ already overflows; float16 blows up at just $e^{11}$. Numerical instability can lead to NaN propagation and vanishing or exploding gradients.


## Prerequisites

- [[Backpropagation]] → (this concept)

The prerequisite is shallow but necessary: numerical problems almost all appear on the **gradient path** (NaN propagation, underflow, vanishing/exploding), rather than in a single forward evaluation. Only by knowing that the backward pass multiplies a long chain of derivatives together can one understand why float16 blows up at $e^{11}$, and why mixed precision must keep FP32 master weights.

## Variants / Lineage

**Core Techniques**

1. **log-sum-exp trick**
   $$\log \sum_i e^{x_i} = c + \log \sum_i e^{x_i - c}, \quad c = \max_i x_i$$
   Used for cross-entropy and for computing the log-likelihood of a [[Causal Language Model]].

2. **softmax max subtraction** (the softmax version of the formula above)
   $$\text{softmax}(x_i) = \frac{e^{x_i - \max x}}{\sum_j e^{x_j - \max x}}$$
   The online softmax in [[Flash Attention]] is precisely the tiled version of this technique.

3. **streaming entropy rebalance**
   Maintains the mean/variance with Welford-style updates during a single-pass scan, avoiding the cancellation error introduced by two-pass scanning.

4. Loss scaling in **mixed precision training**: scale up the loss before backward to prevent float16 gradient underflow, then unscale after backward and before the update.

## vs. Adjacent Concepts

| | Numerical Stability | [[Vanishing Gradient]] | [[Mixed Precision Training]] |
|---|---|---|---|
| Focus | Floating-point precision | Gradient magnitude | Precision/speed trade-off |
| Solution | Mathematically equivalent transformations | Architecture/initialization | Dynamic loss scaling |

## Related

- [[Flash Attention]]
- [[Backpropagation]]
- [[Vanishing Gradient]]
- [[Mixed Precision Training]]
- [[Batch Normalization]]
- [[Layer Normalization]]
- [[Kaiming Initialization]]
- [[Causal Language Model]]
- [[RMSNorm]]

## Appears in

- [[ML Coding Interview Prep]]
- [[A Fix for Softmax and Cross-Entropy]] — ⭐ A complete case study of two floating-point facts, "$1+x$ rounding" and "the signal is smaller than the ulp of the minuend", in softmax / CE; it traces the Slingshot spikes of grokking back to a single line of rounding —— when you see periodic loss spikes, rule out numerical causes first

## Next

- [[Mixed Precision Training]] —— the biggest battleground for the techniques on this page: loss scaling and replacing FP16 with bf16 are all engineering solutions to numerical problems.
- [[Flash Attention]] —— online softmax is precisely the tiled version of the max-subtraction technique; here numerical stability is upgraded from a "trick" to a "prerequisite for the feasibility of the algorithm".
- [[Layer Normalization]] —— the other pillar of training stability.
