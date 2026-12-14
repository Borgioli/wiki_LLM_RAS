---
type: concept
aliases:
  - GNN
  - Graph Neural Network
  - Message Passing Neural Network
  - MPNN
domains: [LLM & Deep Learning]
tags:
  - concept
  - GNN
  - graph-learning
  - message-passing
  - neural-network
updated: 2026-06-04
sources: 2
---

# Graph Neural Networks (GNN)

A family of neural networks that perform message passing on graph structures (nodes + edges). In each layer, every node aggregates features from its neighbor nodes and updates its own representation after a nonlinear transformation, thereby capturing both local and global structural information of the graph. GNNs are a core tool for processing relational, non-Euclidean data.

## Why It Matters

- Naturally suited to non-Euclidean data such as molecular graphs (drug discovery), social networks, knowledge graphs, point clouds, and keypoint graphs.
- In robotic manipulation, [[G-DOOM]] uses a GNN to model a dynamics graph built from keypoints and predict the states of deformable objects.
- Strong mechanistic interpretability: the semantics of nodes/edges correspond directly to physical entities or relations.

## Variants / Lineage

- **GCN (Graph Convolutional Network)**: spectral-domain convolution, Kipf & Welling 2017.
- **GAT (Graph Attention Network)**: attention-weighted aggregation of neighbors.
- **GraphSAGE**: sampling + aggregation, supports inductive inference.
- **GIN (Graph Isomorphism Network)**: theoretically equivalent to the WL graph isomorphism test, one of the most expressive variants.
- **MPNN**: a unified framework that covers most GNN variants.

## vs. Adjacent Concepts

| Concept | Difference |
|---|---|
| [[Transformer]] | A Transformer can be viewed as a GNN on a fully connected graph; GNNs place more emphasis on the inductive bias of sparse graph structure |
| [[World Model]] | GNNs often serve as the structured state representation module of a World Model |
| [[Contrastive Learning]] | A representation learning method that does not depend on graph structure; can be combined with GNNs for graph contrastive learning |

## Related

- [[G-DOOM]]
- [[World Model]]
- [[Transformer]]
- [[Deformable Object Dynamics]]
- [[Contrastive Learning]]

## Appears in

- [[G-DOOM - Learning Latent Graph Dynamics]]
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]] -- MfM uses an evidence-weighted graph U-Net, with higher weights for tracked points and points near the controller
