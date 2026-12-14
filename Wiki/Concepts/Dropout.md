---
type: concept
aliases: [Dropout, Random Deactivation]
domains: [LLM & Deep Learning, Surgery Robotics]
tags: [concept, deep-learning]
updated: 2026-09-22
sources: 3
---
**Dropout** is a regularization technique: during training, it randomly sets the outputs of some neurons to zero with probability p (and rescales the surviving values to compensate), forcing the network not to rely on any single feature and to learn redundant, robust representations; it is turned off at inference.

## Why it matters
- It is equivalent to training an ensemble of a large number of subnetworks within a single network, which effectively suppresses [[Overfitting|overfitting]].
- In [[Andrej Karpathy]]'s from-scratch build of GPT, dropout is applied to the attention weights and the residual paths; it is a standard component for stabilizing the training of a small [[Transformer]] and preventing it from memorizing the training set.
- It is a layer that "behaves differently in training and inference" (similar to [[Batch Normalization]]), so `model.train()/eval()` must be switched correctly.

## vs.

- **vs. [[Batch Normalization]]**: **Both are layers that "behave differently in training and inference", but they are often mistakenly assumed to be interchangeable.** The regularization effect of BN is a side effect (within-batch noise), and its main purpose is to stabilize training; for dropout, regularization is the purpose itself. The two interfere with each other when stacked (the statistics of BN are perturbed by dropout), and in modern Transformers dropout is retained while BN has been replaced by [[Layer Normalization]].
- **vs. weight decay**: Dropout acts on the **activations** (random zeroing), while weight decay acts on the **weights** (pulling them toward zero). The former approximates training an ensemble of a large number of subnetworks, and the latter is an explicit penalty on the parameter norm. The two are often used together.
- **⚠️ vs. large-scale pretraining**: A counterintuitive fact about current practice: **large-model pretraining usually does not use dropout**. When the amount of data far exceeds the number of parameters, overfitting is not the main problem, and dropout instead slows convergence. It survives mainly in fine-tuning and small-data settings, as well as on attention weights.

## Related
- [[Bayesian Neural Network]] · [[Variational Inference]] · [[Uncertainty Quantification]]
- [[Overfitting]]
- [[Transformer]]
- [[Batch Normalization]]
- [[nanoGPT]]

## Appears in
- [[Hidden Markov Neural Networks (HMNN)]] -- **variational DropConnect**: instead of attaching an external dropout layer, it writes "the mean is zeroed out with probability $1-\gamma^v$" into the **definition of the variational approximation** (a two-component Gaussian mixture with shared variance); $\gamma^v$ must be fixed and not learnable, otherwise the derivation of the reparameterized gradient breaks down
- [[Lecture 07 - Building GPT from Scratch]]
- [[QE Neural Networks - Lecture Notes]] -- one of the training heuristics in ECE 559 L6
