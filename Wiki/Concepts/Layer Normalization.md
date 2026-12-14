---
type: concept
aliases:
  - Layer Normalization
  - LayerNorm
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 4
---

**Layer Normalization (LayerNorm)** normalizes over the feature dimension of a single sample (not over the batch dimension): it computes the mean and variance of all features of that sample, then rescales with the learnable parameters γ and β. It is the standard normalization component of the [[Transformer]] architecture.

## Why It Matters

LayerNorm solves the statistical instability that [[Batch Normalization]] suffers with variable-length sequences and small batches, and it behaves identically at inference and training time (no running mean/variance to maintain). In a [[Transformer]], LayerNorm is applied before or after each sublayer (Multi-Head Attention and FFN) and is a key component for stabilizing the training of deep Transformers. Modern [[Large Language Model]]s ([[GPT-2]], [[DeepSeek-R1]], etc.) generally adopt the **pre-norm** variant (LayerNorm placed before the sublayer rather than after it), which trains more stably.


## Prerequisites

- [[Backpropagation]] → [[Batch Normalization]] → (this concept)

[[Batch Normalization]] is a prerequisite rather than a parallel concept: the design motivation of LayerNorm is precisely that **BN statistics are unstable on variable-length sequences and small batches**. Only after knowing that BN computes statistics across samples, needs to maintain a running mean and variance, and fails when batch size=1 can one see what the LN change of "computing statistics within a single sample" solves.

## Variants/Lineage

- **Post-norm**: the configuration of the original Transformer paper, with normalization placed after the residual connection; gradients are unstable when the network is deep.
- **Pre-norm**: normalization is placed at the sublayer input (the mainstream choice); gradients flow more smoothly, which makes it easier to scale beyond a hundred layers.
- **RMSNorm**: drops the mean-centering step and only performs RMS scaling ($\hat{x} = x / \text{RMS}(x)$), requiring less computation; adopted by [[DeepSeek-R1]] and the LLaMA series.
- **With and without bias**: some implementations (such as GPT-2) keep the bias, while others (LLaMA) remove it to save parameters.

## vs.

- **vs. [[Batch Normalization]]**: BN computes statistics across samples (requires a batch) and is strongly affected by batch size; LN computes statistics within a single sample, is accurate even at batch size=1, and is naturally suited to autoregressive language models.
- **vs. RMSNorm**: RMSNorm is a simplified version of LayerNorm that drops the mean term; performance is comparable while speed is slightly higher, and it is gradually becoming the default choice for the new generation of large models.

## Related

- [[Batch Normalization]]
- [[Transformer]]
- [[Large Language Model]]
- [[GPT-2]]
- [[DeepSeek-R1]]
- [[Backpropagation]]
- [[Autograd]]
- [[Vanishing Gradient]]
- [[Kaiming Initialization]]
- [[nanoGPT]]
- [[Andrej Karpathy]]
- [[Flash Attention]]
- [[Arithmetic Intensity]]
- [[Kernel Fusion]]
- [[RMSNorm]]
- [[Tensor Parallelism]]

## Appears in

- [[Lecture 07 - Building GPT from Scratch]]
- [[QE Neural Networks - Week 7]] —— ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models
- [[QE Neural Networks - Week 2]] —— ECE/CS 559 Fall 2026: Training deep networks

## Next

- [[Transformer]] —— Its actual battleground; the placement choice of pre-norm vs. post-norm directly determines whether more than a hundred layers can be trained at all.
- [[Arithmetic Intensity]] —— A counterintuitive piece of accounting: LayerNorm makes up only 0.17% of a transformer's total FLOPs, yet can consume 25% of wall-clock time. **It is the best example of "FLOPs ≠ runtime".**
- [[Numerical Stability]] —— Numerical considerations after RMSNorm drops the mean term.
