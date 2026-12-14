---
type: concept
aliases:
  - Batch Normalization
  - BatchNorm
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 4
---

**Batch Normalization (BatchNorm)** normalizes the pre-activation values of a neural network within each mini-batch (zero mean, unit variance), then restores expressive power through a learnable scale parameter γ and shift parameter β, thereby stabilizing the training of deep networks.

## Why It Matters

BatchNorm was proposed by Ioffe & Szegedy in 2015 to address the problem of **Internal Covariate Shift** in deep network training: the input distribution of each layer changes as parameters are updated, so subsequent layers must constantly adapt, making training slow and unstable. BatchNorm allows the use of larger learning rates, reduces sensitivity to [[Kaiming Initialization]], and provides some regularization effect (random noise within a batch). Understanding BatchNorm is an important milestone in [[Andrej Karpathy]]'s [[makemore]] / [[nanoGPT]] course.


## Prerequisites

- [[Backpropagation]] → [[Kaiming Initialization]] → (this concept)

[[Kaiming Initialization]] is the overlooked prerequisite: the two solve **the same problem at two different moments** —— initialization gets the activation variance right at the start of training, and BN keeps pulling it back during training. Only after seeing the static half can you understand why BN reduces sensitivity to initialization, and why the two are complementary rather than substitutes.

## Variants/Lineage

- **BatchNorm (BN)**: normalizes along the batch dimension; suited to CNNs; statistics are unstable when the batch size is small.
- **[[Layer Normalization]] (LN)**: normalizes along the feature dimension, independent of the batch; the standard choice for [[Transformer]].
- **Instance Normalization (IN)**: normalizes each sample and each channel separately; commonly used in style transfer.
- **Group Normalization (GN)**: normalizes after splitting the channels into groups; outperforms BN with small batches; commonly used in object detection.
- **RMSNorm**: removes mean centering and performs only RMS scaling; computationally lighter; adopted by large models such as [[DeepSeek-R1]].

## vs.

- **vs. [[Layer Normalization]]**: BN computes statistics across samples (batch dimension) and must maintain running mean/variance for inference; LN computes statistics within a single sample, behaves identically at inference and training, and is better suited to [[Transformer]] with variable-length sequences.
- **vs. [[Kaiming Initialization]]**: Kaiming initialization controls activation variance at the start of training; BN keeps normalizing dynamically throughout training; the two are complementary rather than substitutes.
- **vs. Dropout**: Dropout regularizes by randomly dropping neurons; BN stabilizes training through normalization, with a mild regularization effect as a side effect, but its primary purpose is different.

## Related

- [[Layer Normalization]]
- [[Kaiming Initialization]]
- [[Backpropagation]]
- [[Autograd]]
- [[Vanishing Gradient]]
- [[Transformer]]
- [[Large Language Model]]
- [[makemore]]
- [[Andrej Karpathy]]
- [[RMSNorm]]

## Appears in

- [[Lecture 04 - makemore Activations BatchNorm]]
- [[Lecture 05 - makemore Manual Backprop]]
- [[Lecture 06 - makemore WaveNet Hierarchy]]
- [[QE Neural Networks - Week 2]] —— ECE/CS 559 Fall 2026: Training Deep Networks

## Next

- [[Layer Normalization]] —— the direct successor: BN breaks down on variable-length sequences and small batches, while LN switches to within-sample statistics and has become standard in [[Transformer]].
- [[Numerical Stability]] —— the other benefit of normalization, and also what must be re-evaluated when RMSNorm drops the mean term.
