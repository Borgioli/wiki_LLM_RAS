---
type: concept
aliases: [CNN, Convolutional Neural Network]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 7
---
A **Convolutional Neural Network (CNN)** extracts features with local convolution kernels that slide over the input. Through **weight sharing** and **local receptive fields**, it greatly reduces the number of parameters, and as depth increases it progressively enlarges the receptive field, forming hierarchical representations.

## Why It Matters
- Weight sharing + translation equivariance make it efficient on grid data (images, sequences); it was once the dominant architecture in vision.
- [[Andrej Karpathy]]'s makemore WaveNet restructures the MLP into a tree-like, layer-by-layer fusion architecture: each layer merges adjacent characters in pairs, which is essentially a dilated causal 1D convolution — hierarchical sequence modeling from a convolutional perspective.

## vs.

- **vs. [[Multilayer Perceptron]]**: CNN = MLP + two structural priors (weight sharing, local receptive fields). The priors buy a reduction in parameter count and translation equivariance; the price is that the priors must match the data — for non-grid data (point clouds, graphs) they do not hold.
- **vs. [[Vision Transformer (ViT)]]**: **The verdict on this pair has already flipped once.** The inductive bias of CNNs is an advantage on small and medium datasets, but becomes a limitation once the data scale is large enough — ViT does not assume locality and lets the model learn for itself where to look. In the [[CLIP]] paper, ResNet was an explicit baseline and it lost; this is landmark evidence of that flip.
- **vs. causal 1D convolution**: makemore's WaveNet restructuring shows that hierarchical sequence modeling can be done entirely with dilated convolutions — compared with attention, the receptive field of convolution grows **linearly** with depth whereas attention is $O(1)$, which is a structural disadvantage of CNNs for long-range dependencies.

## Related
- [[Multilayer Perceptron]]
- [[Activation Function]]
- [[Batch Normalization]]
- [[Transformer]]
- [[Vision Transformer (ViT)]]

## Appears in
- [[Lecture 06 - makemore WaveNet Hierarchy]]
- [[QE Data Science - Syllabus]] —— Qualifying exam Data Science syllabus: neural network topics (convolutional networks)
- [[QE Neural Networks - Lecture Notes]] —— ECE 559 L7: convolution/pooling, LeNet-5, gradient summation for shared weights
