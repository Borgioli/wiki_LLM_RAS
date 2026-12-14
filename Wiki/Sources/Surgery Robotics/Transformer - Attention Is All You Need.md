---
type: source
aliases:
  - Transformer Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Attention Is All You Need]]"
authors: Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, et al.
venue: NeurIPS 2017
date: 2017-06-12
tags: [transformer, self-attention, sequence-modeling, foundation-model, plwm-background]
updated: 2026-06-04
---
## TL;DR

Flips sequence transduction from "RNN + attention" to "attention is all you need, no recurrence required". The trio of scaled dot-product attention + multi-head attention + sinusoidal positional encoding achieves 28.4 BLEU on WMT 2014 En→De (more than +2.0 BLEU over all previous methods), while using less than 1/4 of the training FLOPs of the previous SOTA. It is the common ancestor of almost all modern backbones, including BERT/GPT/ViT/DiT/Cosmos/SurgWM.

## Key Contributions / Claims

- Self-attention compresses the path length between any two tokens to a constant 1, thoroughly solving the long-range dependency problem of RNNs
- Multi-head attention captures attention patterns from multiple subspaces in parallel
- The encoder-decoder × 6 layers + residual + LayerNorm skeleton became the template for all subsequent backbones

## Involves

- Entities: [[Google Brain]] · [[Google Research]] · [[Ashish Vaswani]]
- Concepts: [[Transformer]] · [[Self-Attention]] · [[Multi-Head Attention]] · [[Positional Encoding]] · [[Foundation Model]]

## Related sources

- [[ResNet - Deep Residual Learning]] — the origin of the residual idea
- [[Diffusion Policy Source Card]] — Transformer backbone used for robot control
- [[Notes - Predictive Latent World Models]]

> See the original paper for details; local PDF [[Attention Is All You Need.pdf]]
