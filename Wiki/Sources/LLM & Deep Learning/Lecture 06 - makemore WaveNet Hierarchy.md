---
type: source
aliases:
  - Lecture 06 - makemore WaveNet
domains: [LLM & Deep Learning]
source_path: "[[06_Building makemore Part 5 Building a WaveNet]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2022-11-20
tags: []
updated: 2026-06-04
---
## TL;DR
Extends the two-layer MLP into a tree-like hierarchical fusion structure, progressively approaching [[WaveNet]] (DeepMind 2016): the context window grows from 3 to 8, and adjacent characters are fused pairwise instead of being flattened all at once. Along the way, the code is PyTorch-ified (`Embedding`, `Flatten`, `Sequential` modules) and the practical development workflow of deep neural networks is demonstrated.

## Key Contributions / Claims
- The core idea of WaveNet: hierarchical, progressive fusion is more expressive than flattening all at once
- `FlattenConsecutive` module: each layer concatenates two adjacent vectors, equivalent to the computation of dilated causal convolution
- The `Sequential` container turns the forward pass into a single-line call and automates parameter collection
- BatchNorm1d bug fix: choosing the correct dimensions when normalizing tensors of shape `(B, T, C)` in training mode

## Involves
- Entities: [[Andrej Karpathy]] · [[makemore]] · [[WaveNet]]
- Concepts: [[Convolutional Neural Network]] · [[Hierarchical Fusion]] · [[Sequence Modeling]] · [[Batch Normalization]]

## Related sources
- [[Lecture 05 - makemore Manual Backprop]]
- [[Lecture 07 - Building GPT from Scratch]]

> See the original text for details.
