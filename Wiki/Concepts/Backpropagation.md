---
type: concept
aliases:
  - Backpropagation
  - Chain Rule
  - Gradient Check
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 8
---

**Backpropagation** is the core algorithm for training neural networks. Using the chain rule, it starts from the loss function and efficiently computes the gradient of every parameter, layer by layer, in reverse along the computation graph, with a time complexity of the same order as a single forward pass.

## Why It Matters

Backpropagation makes gradient descent optimization possible for deep neural networks with billions of parameters. Without efficient gradient computation, the large-scale training described by [[Scaling Laws]] would be impossible. Modern frameworks (PyTorch, JAX) automate backpropagation through [[Autograd]]: researchers only need to define the forward computation graph, and gradients are generated automatically. [[Andrej Karpathy]] implemented backpropagation from scratch in 100 lines of Python in the [[micrograd]] project, an excellent entry point for understanding the algorithm.


## Prerequisites

- **(No prerequisites: this concept is the root of the chain)**

Mathematically, it is just the chain rule plus the observation that "reverse mode is cheaper than forward mode", with **no upstream concept anywhere in the wiki**. This is deliberately left empty rather than padded, because a manufactured prerequisite (such as "understand neural networks first") would only obscure its true position: it is the foundation of the entire deep learning thread in this vault, and everything [[Scaling Laws]] describes rests on the single fact that "gradients can be computed efficiently".

## Variants/Lineage

- **Standard BP**: full-precision (FP32) gradients, used for small-scale training or debugging.
- **Mixed-precision backpropagation**: used with [[Mixed Precision Training]], with FP16 forward and FP32 gradients; requires loss scaling to prevent underflow.
- **Gradient Checkpointing**: trades recomputation for GPU memory by saving only some activations and recomputing intermediate states during the backward pass; a standard technique in large model training.
- **Truncated BPTT**: truncates the backpropagated time steps in sequence models, avoiding [[Vanishing Gradient]] and reducing compute cost.
- **[[ZeRO Optimization]]**: in distributed training, gradients and optimizer states are stored in shards, and backward pass results are aggregated across devices.

## vs.

- **vs. [[Autograd]]**: Autograd is the **mechanism that automates** backpropagation (building the computation graph and invoking BP automatically), while backpropagation is the underlying mathematical algorithm; the relationship between them is that of implementation and principle.
- **vs. numerical differentiation**: numerical differentiation (finite difference) has low accuracy and high cost (one forward pass per parameter); it is used only for gradient checking (gradient check), not for actual training.
- **vs. forward-mode automatic differentiation**: forward mode scales linearly with the number of input dimensions and suits cases with few inputs and many outputs; backpropagation (reverse mode) suits many inputs and few outputs (a scalar loss), which exactly matches neural network training.

## Related

- [[Autograd]]
- [[Vanishing Gradient]]
- [[Mixed Precision Training]]
- [[ZeRO Optimization]]
- [[Kaiming Initialization]]
- [[Batch Normalization]]
- [[Layer Normalization]]
- [[Transformer]]
- [[Large Language Model]]
- [[micrograd]]
- [[Andrej Karpathy]]
- [[Scaling Laws]]
- [[Numerical Stability|Numerical Stability]]

## Appears in

- [[Lecture 01 - micrograd Intro to Backpropagation]]
- [[Lecture 05 - makemore Manual Backprop]]
- [[Overthink Ep145 - AI Chatbots]]
- [[QE Data Science - Syllabus]] -- Qualifying exam Data Science syllabus: neural network topic (backpropagation algorithm)
- [[QE Neural Networks - Lecture Notes]] -- ECE 559 L6: chain rule derivation, matrix form, and training heuristics
- [[QE Neural Networks - Week 1]] -- ECE/CS 559 Fall 2026: deep network fundamentals
- [[QE Neural Networks - Midterm]] -- ECE/CS 559 Fall 2026: actual midterm and make-up exam questions

## Next

- [[Autograd]] -- From algorithm to implementation: how the computation graph is automatically built and traversed ([[micrograd]] walks through the whole process in 100 lines of Python).
- [[Activation Checkpointing]] -- The backward pass needs the activations of every layer from the forward pass, a constraint that directly gave rise to the trade of "don't store, recompute when needed".
- [[Vanishing Gradient]] -- The main failure mode of backpropagation, and also the reason [[Layer Normalization]] / residual connections exist.
