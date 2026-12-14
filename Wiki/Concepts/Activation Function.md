---
type: concept
aliases: [ReLU, tanh, Activation Function]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 4
---
**Activation functions** are elementwise nonlinearities applied to neuron outputs (tanh, ReLU, GELU, etc.) that give a network the ability to fit nonlinear functions; without them, a multilayer fully connected network collapses into a single linear transformation.

## Why It Matters
- Determines how gradients pass through the network: the derivatives of tanh/sigmoid approach zero in the saturated regions, causing [[Vanishing Gradient|vanishing gradients]]; tracking the fraction of outputs that fall in the saturated regions can diagnose "dead neurons".
- [[Andrej Karpathy]] demonstrates in makemore that poor initialization causes heavy tanh saturation and prevents gradients from propagating back, so [[Kaiming Initialization|weight initialization]] and [[Batch Normalization]] are needed to keep the activation distribution healthy.
- ReLU alleviates saturation but suffers from the "dying ReLU" problem; GELU is a common choice in [[Transformer]].

## vs.

- **vs. linear layers**: **this one missing piece is everything** -- without nonlinearity, the composition of any number of linear transformations is still a linear transformation, and depth is completely meaningless. This is the sole reason it exists; everything else (whether to choose ReLU or GELU) is a second-order question.
- **vs. [[Batch Normalization]] / [[Layer Normalization]]**: often discussed together because both affect the activation distribution, but they act in opposite directions -- normalization **pulls** the distribution **back** into a healthy range, whereas activation functions **deliberately** create nonlinearity (and therefore also saturation). The two are complementary: normalization exists precisely so that activation functions operate in the non-saturated region.
- **⚠️ vs. [[Arithmetic Intensity]]**: a counterintuitive empirical finding -- **GeLU and ReLU are equally fast on GPUs**. The intensity of both is far below the hardware's critical threshold, so cost is determined entirely by HBM data movement rather than arithmetic complexity. "Switching to a cheaper activation function" is an ineffective optimization.

## Related
- [[Vanishing Gradient]]
- [[Kaiming Initialization]]
- [[Batch Normalization]]
- [[Multilayer Perceptron]]
- [[Gated Linear Unit (GLU)]]

## Appears in
- [[Lecture 04 - makemore Activations BatchNorm]]
- [[QE Neural Networks - Lecture Notes]] -- ECE 559 L2 activation function table; tanh / logistic derivative shortcuts
