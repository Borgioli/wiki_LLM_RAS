---
type: source
domains: [LLM & Deep Learning]
source_path: "[[02_The spelled out intro to language modeling building makemore]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2022-09-07
tags: []
updated: 2026-06-04
---
## TL;DR
Uses a character-level bigram model to introduce two equivalent paths for language modeling: count normalization and gradient descent (a single linear layer + softmax). Also introduces [[Negative Log-Likelihood]] as the loss function, along with the correct way to use [[Tensor Broadcasting]]. Both paths converge to the same model weights.

## Key Contributions / Claims
- Language model = assigning probabilities to sequences; next-token prediction is the unifying framework
- The counting path and the gradient path are equivalent, but the gradient path can scale to arbitrary context lengths
- The `keepdim=True` rule: when summing along an axis and then broadcasting back, the dimension must be preserved
- Model smoothing = adding fake counts, which is equivalent to regularization

## Involves
- Entities: [[Andrej Karpathy]] · [[makemore]]
- Concepts: [[Language Model]] · [[Negative Log-Likelihood]] · [[Softmax]] · [[Tensor Broadcasting]] · [[One-Hot Encoding]]

## Related sources
- [[Lecture 01 - micrograd Intro to Backpropagation]]
- [[Lecture 03 - makemore MLP Language Model]]

> See the original text for details.
