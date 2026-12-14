---
type: entity
category: system
aliases:
  - makemore
domains:
  - LLM & Deep Learning
tags:
  - library
  - language-model
  - education
updated: 2026-06-04
sources: 5
---

[[Andrej Karpathy]]'s teaching project on character-level language models, the companion code for Zero to Hero Lectures 02-06. It evolves step by step from a bigram model to a hierarchical CNN architecture modeled on [[WaveNet]], driven by the task of "generating more human-like names".

## Key facts

- Starting point: a bigram count table (Lecture 02); end point: a multi-layer dilated causal CNN modeled on [[WaveNet]] (Lecture 06).
- Intermediate stops: an MLP language model (in the style of Bengio 2003), [[Batch Normalization]], and residual connections.
- Demonstrates the effect of [[Kaiming Initialization]] and [[Batch Normalization]] on training stability.
- The same task runs through multiple lectures, making it easy to compare the expressiveness and convergence speed of different architectures side by side.
- GitHub repository: `karpathy/makemore`.

## Related

- [[Andrej Karpathy]] — Author
- [[WaveNet]] — Reference architecture for Lecture 06
- [[Batch Normalization]] — A regularization technique explained in detail
- [[Kaiming Initialization]] — Dedicated topic on weight initialization
- [[Vanishing Gradient]] — Motivating background on training problems in deep networks
- [[nanoGPT]] — Follow-up project in the Zero to Hero series
- [[Large Language Model]] — The course's ultimate target field

## Appears in

- [[Lecture 02 - makemore Bigram Language Model]]
- [[Lecture 03 - makemore MLP Language Model]]
- [[Lecture 04 - makemore Activations BatchNorm]]
- [[Lecture 05 - makemore Manual Backprop]]
- [[Lecture 06 - makemore WaveNet Hierarchy]]
