---
type: source
domains: [LLM & Deep Learning]
source_path: "[[05_Building makemore Part 4 Becoming a Backprop Ninja]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2022-10-11
tags: []
updated: 2026-06-04
---
## TL;DR
Delete `loss.backward()` and derive the entire backpropagation path by hand at the tensor level: cross-entropy → linear → tanh → [[Batch Normalization]] → embedding. The goal is to build "backprop ninja" intuition: being able to quickly recognize where gradients flow and spot training pathologies, without relying on black-box autograd.

## Key Contributions / Claims
- Backpropagation is a leaky abstraction: autograd is no substitute for understanding gradient flow
- BatchNorm backpropagation has a non-obvious term arising from Bessel's correction (`1/(n-1)` vs `1/n`)
- Joint backpropagation through cross-entropy + softmax simplifies to `probs - one_hot(Y)`, which is efficient and stable
- The `cmp()` utility: compares hand-written gradients vs `t.grad`, reporting exact/approx/maxdiff

## Involves
- Entities: [[Andrej Karpathy]] · [[makemore]]
- Concepts: [[Backpropagation]] · [[Batch Normalization]] · [[Chain Rule]] · [[Automatic Differentiation]] · [[Gradient Checking]]

## Related sources
- [[Lecture 04 - makemore Activations BatchNorm]]
- [[Lecture 06 - makemore WaveNet]]

> See the original for details.
