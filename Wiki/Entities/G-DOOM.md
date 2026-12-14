---
type: entity
category: system
aliases:
  - G-DOOM
domains:
  - Surgery Robotics
tags:
  - deformable-object
  - gnn
  - contrastive-learning
  - sim-to-real
  - world-model
updated: 2026-06-26
sources: 1
---

G-DOOM is a classic baseline for deformable object manipulation published by a team from NUS (National University of Singapore) in T-RO 2022. It models the state transitions of soft/deformable objects with a **keypoint graph GNN + contrastive-learning latent dynamics**, supports zero-shot Sim-to-Real transfer, and validated the effectiveness of geometric-prior-guided dynamics prediction on tasks such as cloth folding and sponge deformation.

## Key facts

- **Publication**: NUS, *IEEE Transactions on Robotics* 2022
- **Method**:
  - **Graph representation**: extracts keypoints from point clouds/depth images and builds a graph structure (nodes = keypoints, edges = local constraints)
  - **GNN dynamics**: a graph neural network performs forward prediction of the deformation state
  - **Contrastive learning**: trains the latent encoder with contrastive self-supervision to improve generalization
- **Transfer**: zero-shot [[Sim-to-Real Transfer]] (trained in simulation, tested in the real world)
- **Limitations**: keypoint extraction depends on reliable perception; limited handling of large deformations/topological changes
- **Standing**: an important baseline in deformable object manipulation, often compared with [[RopeDreamer]] and [[ManiGaussian]]

## Related

- [[Deformable Object Dynamics]] — core problem area
- [[David Hsu]] — NUS author / PI
- [[Sim-to-Real Transfer]] — key evaluation dimension
- [[RopeDreamer]] — an RSSM world model approach focused on DLOs, serving as a contrast
- [[Deformable Linear Objects (DLO)]] — one of the object types covered by G-DOOM
- [[ManiGaussian]] — a newer approach combining Gaussian rendering + dynamics prediction
- [[Robot Manipulation]] — main application area
- [[World Model]] — the overarching paradigm for latent dynamics models
- [[Cross-Entropy Method (CEM)]]

## Appears in

_(No source cards cite this directly yet; see [[index]] or related hubs)_
