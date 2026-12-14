---
type: source
aliases:
  - ResNet
  - ResNet Source Card
  - Residual Learning
  - Residual Connection
  - Skip Connection
  - Vision Backbone
domains: [Surgery Robotics]
source_path: "[[Notes_Deep Residual Learning for Image Recognition (ResNet)]]"
authors: Kaiming He, Xiangyu Zhang, Shaoqing Ren, Jian Sun
venue: CVPR 2016 (Best Paper) · ILSVRC 2015 Winner
date: 2015-12-10
tags: [resnet, residual-learning, vision-backbone, cnn, plwm-background]
updated: 2026-06-04
---
## TL;DR

Introduces the **y = F(x) + x** residual identity shortcut, turning "depth degradation" from a hard optimization problem into an identity preconditioning problem. ResNet-152 reaches a top-5 error rate of 3.57% (ensemble) on ImageNet, winning four first places at ILSVRC 2015. It is the basis of the residual stream in later surgical vision models (SurgWM ST-Transformer, Cosmos-H VLM backbone) and in almost all VLA vision encoders.

## Key Contributions / Claims

- The identity shortcut adds no extra parameters and lets SGD learn a "residual perturbation" rather than the full mapping, solving the degradation problem in deep networks
- Networks with 1000+ layers can still be trained on CIFAR-10
- The residual + LayerNorm pattern was inherited directly by the Transformer (`x + Sublayer(x)`), becoming the design paradigm of almost all modern backbones

## Involves

- Entities: [[Microsoft Research]] · [[Kaiming He]]
- Concepts: [[Residual Learning]] · [[Skip Connection]] · [[Deep Learning]] · [[Vision Backbone]]

## Related sources

- [[Transformer Source Card]] — a direct continuation of the residual idea in sequence modeling
- [[Notes - Predictive Latent World Models]]

> See the original paper for details; local PDF [[Deep Residual Learning for Image Recognition (ResNet).pdf]]
