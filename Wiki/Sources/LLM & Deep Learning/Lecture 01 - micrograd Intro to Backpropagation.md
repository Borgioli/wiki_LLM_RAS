---
type: source
domains: [LLM & Deep Learning]
source_path: "[[01_The spelled out intro to neural networks and backpropagation building micrograd]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2022-08-16
tags: []
updated: 2026-06-04
---
## TL;DR
Implementing [[micrograd]] from scratch: a roughly 150-line, pure-Python scalar automatic differentiation engine plus a minimal neural network library. By manually deriving the local derivative of each operation and applying the chain rule, one builds a complete intuition for [[Backpropagation]]. All the math is equivalent to [[PyTorch]]; the only difference is efficiency (tensors vs. scalars).

## Key Contributions / Claims
- The `Value` object wraps a scalar value, its gradient, and the computation graph; the `_backward` closure implements the local chain rule
- Critical bug: when the same node is used multiple times, one must use `grad +=` (accumulate) rather than overwrite
- A topological sort + calling `_backward` in reverse order is the complete backward pass
- Neural network = mathematical expression; all the extra complexity of PyTorch/JAX is in efficiency, not in the math

## Involves
- Entities: [[Andrej Karpathy]] · [[micrograd]]
- Concepts: [[Backpropagation]] · [[Automatic Differentiation]] · [[Chain Rule]] · [[Computation Graph]] · [[Multilayer Perceptron]]

## Related sources
- [[Lecture 02 - makemore Bigram Language Model]]
- [[Lecture 04 - makemore Activations BatchNorm]]

> See the original text for details.
