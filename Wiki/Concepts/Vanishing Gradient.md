---
type: concept
aliases:
  - Vanishing Gradient
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-06-25
sources: 3
---

**Vanishing Gradient** refers to the phenomenon in which, during [[Backpropagation]] through a deep neural network, the error gradient shrinks exponentially as the number of layers increases, so that the early layers near the input receive almost no effective updates and training stalls.

## Why It Matters

The vanishing gradient is one of the core challenges in training deep networks, and it directly limited the effective depth that early RNNs / deep MLPs could learn. The effort to overcome this challenge gave rise to a series of key techniques such as [[Batch Normalization]], [[Layer Normalization]], and [[Kaiming Initialization]], and it is also an important part of the background to the [[Transformer]] replacing the LSTM in sequence modeling (the attention mechanism provides direct gradient paths). [[Andrej Karpathy]] repeatedly stresses in courses such as [[nanoGPT]] the key role of initialization and normalization in avoiding vanishing gradients.

## Variants / Lineage

- **Exploding Gradient**: the opposite of the vanishing gradient; gradients are amplified exponentially through the deep layers, making parameter updates unstable. It is common in RNNs without gradient clipping.
- **Long-Range Dependency problem**: the manifestation of the vanishing gradient along the time dimension. RNNs have difficulty passing information across long sequences, which is why LSTM and GRU were designed.
- **Dead ReLU**: the ReLU activation function has zero gradient when its input is always negative. This is a local form of vanishing gradient that can be mitigated with Leaky ReLU or GELU.

## vs.

- **vs. Exploding Gradient**: vanishing makes updates too small (the model cannot learn), while exploding makes updates too large (divergence); the former is harder to detect, whereas the latter usually triggers NaN/Inf and raises an outright error.
- **vs. [[Numerical Stability]]**: the vanishing gradient is a problem of training dynamics, whereas numerical stability is a problem of floating-point precision; the two can coexist and exacerbate each other (e.g., small gradients underflow directly under FP16).
- **vs. Underfitting**: underfitting may stem from insufficient model capacity, whereas with vanishing gradients the training process cannot optimize effectively (even if the model is large enough, the early layers are learned poorly).

## Related

- [[Backpropagation]]
- [[Autograd]]
- [[Activation Function]]
- [[Batch Normalization]]
- [[Layer Normalization]]
- [[Kaiming Initialization]]
- [[Transformer]]
- [[Mixed Precision Training]]
- [[Numerical Stability]]
- [[nanoGPT]]
- [[Andrej Karpathy]]
- [[micrograd]]

## Appears in

- [[Lecture 04 - makemore Activations BatchNorm]]
- [[QE Neural Networks - Lecture Notes]] -- ECE 559 L6: the repeated multiplication of many $f'$ and $w$ factors leads to vanishing/exploding gradients
- [[QE Neural Networks - Week 2]] -- ECE/CS 559 Fall 2026: training deep networks
