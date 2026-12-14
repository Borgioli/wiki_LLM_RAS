---
type: source
domains: [LLM & Deep Learning]
source_path: "[[03_Building makemore Part 2 MLP]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2022-09-12
tags: []
updated: 2026-06-04
---
## TL;DR
Implements an MLP character-level language model following [[Bengio et al. 2003]]: fixed-length context window → concatenated word embeddings → hidden layer (tanh) → output logits. Introduces standard ML engineering practices such as train/validation/test splits, mini-batches, and learning rate tuning.

## Key Contributions / Claims
- Word embeddings share a single lookup table `C`, implemented with fancy indexing, which is equivalent to `one_hot @ C` but much faster
- `view` reshapes at zero cost (no memory allocation), whereas `cat` allocates new memory
- Use `F.cross_entropy` instead of a hand-written NLL: numerically stable + faster
- A train/dev/test split is mandatory: use dev to tune hyperparameters, and use test only once

## Involves
- Entities: [[Andrej Karpathy]] · [[makemore]] · [[Bengio et al. 2003]]
- Concepts: [[Word Embedding]] · [[Multilayer Perceptron]] · [[Cross-Entropy Loss]] · [[Hyperparameter Tuning]] · [[Overfitting]]

## Related sources
- [[Lecture 02 - makemore Bigram Language Model]]
- [[Lecture 04 - makemore Activations BatchNorm]]

> See the original text for details.
