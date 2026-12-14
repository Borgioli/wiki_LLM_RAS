---
type: concept
aliases: [MLP, Multilayer Perceptron]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-12-05
sources: 7
---
A **Multilayer Perceptron (MLP)** is a feedforward neural network built by stacking fully connected layers with nonlinear [[Activation Function|activation functions]] between them. It is the most basic differentiable function approximator.

## Why it matters
- [[Andrej Karpathy]]'s [[makemore]] reproduces a [[Bengio et al. 2003]]-style character-level language model: context characters are looked up in a [[Word Embedding|word embedding]] table and concatenated → hidden-layer tanh → output logits → [[Softmax]]. It is the minimal skeleton for understanding neural language models.
- Widening/deepening an MLP allows it to approximate arbitrary functions, and it is the direct origin of the FFN sublayer in the later [[Transformer]].

## vs.

- **vs. [[Transformer]]**: the Transformer's FFN sublayer **is** an MLP; the two are not competitors. Everything the Transformer adds lies in the attention half (how tokens interact), while the MLP half handles per-token feature transformation. Interestingly, the MLP accounts for most of the parameters, and it is precisely this half that [[Mixture of Experts (MoE)]] sparsifies.
- **vs. [[Convolutional Neural Network]]**: a CNN is an **MLP with constraints**: weight sharing + local receptive fields. The constraints buy a lower parameter count and translation equivariance, at the cost that the prior assumption (locality) must match the data. The significance of [[Vision Transformer (ViT)]] is precisely that it showed this prior can be dropped when there is enough data.
- **vs. linear layer**: the only difference is a nonlinear [[Activation Function|activation function]], but that one piece is everything: without it, the composition of any number of linear transformations is still a linear transformation, and depth is completely meaningless.

## Related
- [[Activation Function]]
- [[Word Embedding]]
- [[Softmax]]
- [[Cross-Entropy Loss]]
- [[Transformer]]
- [[Backpropagation]]
- [[makemore]]
- [[Gated Linear Unit (GLU)]]
- [[Mixture of Experts (MoE)]]

## Appears in
- [[Lecture 01 - micrograd Intro to Backpropagation]]
- [[Lecture 03 - makemore MLP Language Model]]
- [[QE Data Science - Syllabus]] — Qualifying Exam Data Science syllabus: neural network topics (perceptron)
- [[QE Neural Networks - Lecture Notes]] — ECE 559: perceptron, XOR requires two layers, proof of the convergence theorem
