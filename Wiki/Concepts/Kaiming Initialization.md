---
type: concept
aliases:
  - Kaiming Initialization
  - Weight Initialization
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-06-04
sources: 3
---

**Kaiming Initialization (also known as He Initialization)** is a weight initialization scheme for neural networks. By accounting for the nonlinearity of the activation function (especially ReLU), it derives a standard deviation for weight initialization that keeps the output variance of each layer stable, preventing [[Vanishing Gradient]] or exploding gradients early in the training of deep networks.

## Why it matters

Weight initialization determines the strength of the gradient signal in [[Backpropagation]] from the very first step. If the initialization is too small, the signal decays layer by layer ([[Vanishing Gradient]]); if it is too large, the signal blows up (gradient explosion). Xavier initialization assumes linear activations and is inaccurate for ReLU-like activation functions; Kaiming initialization corrects the derivation based on the dead-zone property of ReLU (the expected value is about half that of the input), and has become the default initialization choice for networks using ReLU/LeakyReLU. PyTorch's `torch.nn.init.kaiming_normal_` / `kaiming_uniform_` directly implement this scheme. [[Andrej Karpathy]] specifically discusses the effect of initialization on training stability in the [[makemore]] series.

## Variants / Lineage

- **Kaiming Normal**: weights are sampled from a normal distribution with mean 0 and standard deviation $\sqrt{2/n_{in}}$ (ReLU mode).
- **Kaiming Uniform**: sampled from a uniform distribution over $[-\sqrt{6/n_{in}}, \sqrt{6/n_{in}}]$; used by default in PyTorch `Linear` layers.
- **Xavier (Glorot) initialization**: the predecessor; assumes linear activations, uses $\sqrt{2/(n_{in}+n_{out})}$, and is suited to tanh/sigmoid.
- **Fan-in vs. Fan-out mode**: Kaiming supports computation based on either the input dimension (fan-in, the standard choice) or the output dimension (fan-out); the choice depends on an analysis of the direction of information flow.

## vs.

- **vs. [[Batch Normalization]]**: Kaiming initialization controls activation variance **at the start of training**; BN normalizes dynamically **throughout the entire training process**. The two are complementary: with BN, the network is less sensitive to initialization, but good initialization can speed up convergence in early training.
- **vs. zero initialization / small random initialization**: zero initialization fails to break symmetry (all neurons receive the same gradient); random values that are too small cause vanishing gradients; Kaiming provides variance-optimal random initialization.
- **vs. [[Layer Normalization]]**: LN normalizes activation values at runtime; Kaiming only sets the weights initially and does not affect runtime behavior.

## Related

- [[Backpropagation]]
- [[Autograd]]
- [[Vanishing Gradient]]
- [[Batch Normalization]]
- [[Layer Normalization]]
- [[Large Language Model]]
- [[makemore]]
- [[nanoGPT]]
- [[Andrej Karpathy]]
- [[Transformer]]

## Appears in

- [[Lecture 04 - makemore Activations BatchNorm]]
- [[QE Neural Networks - Week 2]] -- ECE/CS 559 Fall 2026: Training Deep Networks
- [[QE Neural Networks - Midterm]] -- ECE/CS 559 Fall 2026: Actual Midterm and Make-up Exam Questions
