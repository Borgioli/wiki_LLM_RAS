---
type: source
aliases:
  - G-DOOM Source Card
domains: [Surgery Robotics]
source_path: "[[Notes_Learning Latent Graph Dynamics for Visual Manipulation of Deformable Objects]]"
authors: Xiao Ma, David Hsu, Wee Sun Lee
venue: IEEE Transactions on Robotics (T-RO 2022)
date: 2022-03-05
tags: []
updated: 2026-06-04
---
## TL;DR

Deformable objects (ropes, cloth) are represented as graph neural network latent dynamics over sparse keypoints, then closed in the loop with MPC. Three-step pipeline: Transporter Networks extract keypoints without supervision → Recurrent Graph Dynamics (TGConv + MGF pooling + RNN belief) models latent transitions → graph-based CEM/MPC. After training in NVidia Flex/SoftGym, it transfers zero-shot to a real Kinova Gen3 robot; it outperforms PlaNet and CFM across the board on rope straightening and cloth flattening/folding tasks. It is a classic strong baseline in the field of surgical deformable object manipulation.

## Key contributions / claims

- Sparse keypoints + graph structure serve as a strong inductive bias, efficiently modeling deformable dynamics under a pick-place action space
- MGF pooling captures higher-order statistics and outperforms Mean/Max pooling
- Hinge loss contrastive learning is more robust than InfoNCE (ablation: a drop of 30–60 pp on all tasks)
- Zero-shot sim-to-real, with no need for domain randomization

## Involves

- Entities: [[National University of Singapore]] · [[David Hsu]]
- Concepts: [[Latent Dynamics]] · [[Graph Neural Networks (GNN)]] · [[Deformable Object Manipulation]] · [[Model Predictive Control (MPC)]] · [[Contrastive Learning]] · [[Sim-to-Real Transfer]]
- [[Cross-Entropy Method (CEM)]]

## Related sources

- [[RopeDreamer]] · [[Real-to-Sim Deformable Object Manipulation]] · [[Notes - Predictive Latent World Models]]

> See the original text for details.
