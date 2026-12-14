---
type: concept
aliases: [Deep Learning]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 1
---
**Deep learning** is a machine learning paradigm that uses multi-layer neural networks to learn hierarchical feature representations end to end from raw data. It relies on [[Backpropagation|backpropagation]] + gradient descent to optimize vast numbers of parameters, and its capability keeps improving as depth, data, and compute grow (see [[Scaling Laws]]).

## Why It Matters
- It replaces hand-crafted feature engineering: lower layers learn edges/characters, higher layers learn semantics/concepts, making it the unifying engine of modern AI.
- Its architectural lineage ties together almost every concept in this field: [[Multilayer Perceptron]] → [[Convolutional Neural Network]] (residual connections let networks reach over a hundred layers, see ResNet) → [[Transformer]] → [[Large Language Model]].
- The ability to scale training depends on a set of engineering pillars: [[Batch Normalization]], [[Kaiming Initialization]], [[Activation Function]], [[Dropout]], [[Mixed Precision Training]].

## vs.

- **vs. traditional machine learning (SVM / random forest / hand-crafted features)**: the dividing line is **where the representation comes from** -- traditional methods require people to design features first, whereas deep learning learns hierarchical representations end to end from raw data. The price is data and compute requirements that are orders of magnitude higher, plus the loss of feature interpretability (which is exactly the gap [[Mechanistic Interpretability]] aims to fill).
- **vs. [[Self-Supervised Learning]]**: this page is about **methodology** (multi-layer networks + backpropagation), while that page is about **where the supervision signal comes from**. The two are orthogonal -- deep learning was initially built entirely on human annotation, and self-supervision was the later step that drove the cost of annotation down to zero, which is also the precondition that allowed [[Scaling Laws]] to play out.
- **vs. [[Scaling Laws]]**: this page is the **source** of capability, while that page is the **law** governing how capability grows. Conflating the two leads to mistaken inferences such as "deeper is always better" -- the independent variables of a scaling law are compute and data, not the number of layers.
- **vs. symbolic AI / GOFAI**: its historical opposite. What is worth remembering is that the boundary between the two is being renegotiated by [[Agent Loop]] and [[Tool Use]] -- letting neural networks call symbolic tools (calculators, code execution, retrieval) rather than requiring them to internalize symbolic reasoning.

## Related
- [[Backpropagation]]
- [[Multilayer Perceptron]]
- [[Convolutional Neural Network]]
- [[Transformer]]
- [[Large Language Model]]
- [[Representation Learning]]
- [[Scaling Laws]]
- [[Andrej Karpathy]]

## Appears in
- [[ResNet - Deep Residual Learning]]
