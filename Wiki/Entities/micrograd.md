---
type: entity
category: system
aliases:
  - micrograd
domains:
  - LLM & Deep Learning
tags:
  - library
  - autograd
  - education
updated: 2026-06-04
sources: 1
---

A scalar automatic differentiation engine of about 150 lines of pure Python implemented by [[Andrej Karpathy]]; it is the companion code for Zero to Hero Lecture 01, dedicated to teaching the principles of [[Backpropagation]] and [[Autograd]].

## Key facts

- Depends only on the Python standard library, with no NumPy; each value (a `Value` object) stores its data, gradient, and backpropagation function.
- Builds a dynamic computational graph through operator overloading; calling `.backward()` triggers chain-rule differentiation.
- Its architecture corresponds one-to-one with PyTorch autograd, making it a minimal readable model for understanding PyTorch internals.
- GitHub repository: `karpathy/micrograd`, about 5k+ stars (as of 2024).
- Comes with a minimalist neural network library (`nn.py`) that demonstrates how to build an MLP on top of micrograd.

## Related

- [[Andrej Karpathy]] — author
- [[Backpropagation]] — core algorithm demonstrated
- [[Autograd]] — computational mechanism implemented
- [[Vanishing Gradient]] — optimization difficulty discussed in the teaching material
- [[makemore]] — follow-up project in the Zero to Hero series

## Appears in

- [[Lecture 01 - micrograd Intro to Backpropagation]]
