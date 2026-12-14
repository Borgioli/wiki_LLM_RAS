---
type: concept
aliases:
  - Autograd
  - Automatic Differentiation
  - Computational Graph
domains:
  - LLM & Deep Learning
  - Interview Prep
tags: []
updated: 2026-06-04
sources: 7
---

**Autograd** is PyTorch's automatic differentiation engine. It tracks all tensor operations by dynamically building a **computational graph**, and automatically generates the [[Backpropagation]] code when `.backward()` is called, so there is no need to derive gradient formulas by hand.

## Why It Matters

Autograd is a core piece of infrastructure in modern deep learning frameworks, letting researchers focus on model design instead of gradient derivation. Understanding the internals of Autograd is a frequently tested topic in deep learning interviews and an essential skill for debugging gradient anomalies (NaN, gradients not updating). [[Andrej Karpathy]] reproduced the core logic of Autograd from scratch in the [[micrograd]] project, which is a classic resource for learning this mechanism.

## Variants / Lineage

Common interview topics and mechanism details:

- **`requires_grad` and leaf tensors**: By default, only leaf tensors (created by the user, not intermediate computation results) retain gradients; gradients of intermediate nodes are freed after computation to save memory.
- **`_version` counter**: Each in-place operation increments the tensor's version number by 1; if an old version that the gradient computation depends on is no longer valid, PyTorch raises a `RuntimeError`, preventing incorrect gradients.
- **in-place vs. out-of-place**: In-place operations (e.g. `x += 1`) modify the original tensor storage and destroy intermediate values needed for backpropagation; use them with caution on tensors that require gradients.
- **`clone()` vs. `detach()`**: `clone()` creates a copy but keeps the connection to the computational graph; `detach()` cuts the gradient flow and is commonly used to stop gradient propagation (e.g. target network).
- **`torch.no_grad()`**: A context manager that disables gradient tracking during inference, saving GPU memory and computation.
- **Higher-order gradients**: `create_graph=True` allows differentiating gradients again, used in meta-learning algorithms such as MAML.

## vs.

- **vs. [[Backpropagation]]**: Backpropagation is the mathematical algorithm (chain rule), and Autograd is its engineering implementation; Autograd automates the entire process of "building the computational graph -> calling BP".
- **vs. JAX `grad`**: JAX uses functional transformations (`jax.grad`) based on static tracing, which is more amenable to XLA compilation optimization; PyTorch Autograd's dynamic graph is more flexible and more intuitive to debug.
- **vs. TF `GradientTape`**: The gradient tracking mechanism of TensorFlow 2's eager mode, with semantics close to Autograd but a different API style.

## Related

- [[Backpropagation]]
- [[micrograd]]
- [[Andrej Karpathy]]
- [[Vanishing Gradient]]
- [[Mixed Precision Training]]
- [[Batch Normalization]]
- [[Layer Normalization]]
- [[Kaiming Initialization]]
- [[Large Language Model]]
- [[Numerical Stability]]

## Appears in

- [[Lecture 01 - micrograd Intro to Backpropagation]]
- [[Lecture 05 - makemore Manual Backprop]]
- [[ML Coding Interview Prep]]
- [[OpenAI Research Interview Organized Prep]]
- [[OpenAI Research Interview Public Questions]]
- [[QE Neural Networks - Week 1]] -- ECE/CS 559 Fall 2026: Deep Network Fundamentals
