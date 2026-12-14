---
type: source
domains: [LLM & Deep Learning]
source_path: "[[04_Building makemore Part 3 Activations & Gradients, BatchNorm]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2022-10-04
tags: []
updated: 2026-06-04
---
## TL;DR
An in-depth dissection of the internals of a deep MLP: forward activation statistics, backward gradient statistics, and the two typical classes of bugs caused by improper initialization (the "hockey stick" loss curve, and dead neurons from tanh saturation). It introduces [[Kaiming Initialization]] and [[Batch Normalization]] as systematic solutions, and builds a complete toolbox for training diagnostics.

## Key Contributions / Claims
- Bug 1: output layer weights too large → extreme logits → softmax confidently wrong → loss explodes; fixed by initializing with small weights
- Bug 2: hidden layer `W1` too large → tanh saturation → vanishing gradients; fixed with Kaiming scaling
- [[Batch Normalization]]: normalizes the pre-activations of each batch so that mean ≈ 0 and variance ≈ 1, completely decoupling initialization from activation statistics
- Diagnostic tools: activation histograms, gradient histograms, update:data ratio curves

## Involves
- Entities: [[Andrej Karpathy]] · [[makemore]]
- Concepts: [[Batch Normalization]] · [[Kaiming Initialization]] · [[Vanishing Gradient]] · [[Activation Function]] · [[Weight Initialization]]

## Related sources
- [[Lecture 03 - makemore MLP Language Model]]
- [[Lecture 05 - makemore Manual Backprop]]

> See the original text for details.
