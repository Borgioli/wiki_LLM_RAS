---
type: concept
aliases:
  - Sinkhorn-Knopp Clustering
  - Online Clustering
  - SwAV Clustering
  - Sinkhorn Knopp
  - Optimal Transport Clustering
domains:
  - LLM & Deep Learning
  - Surgery Robotics
tags: []
updated: 2026-06-08
sources: 2
---

**Sinkhorn-Knopp Clustering (SwAV-style online clustering)** uses **Sinkhorn-Knopp iterations** (entropy-regularized normalization from optimal transport) to perform a **balanced soft assignment** of a batch of features to a set of prototypes/centroids, preventing all samples from collapsing into a few clusters. It originates from the SwAV self-supervised method and is a standard technique for online clustering without negative samples.

## Why It Matters

In [[SurgFUTR]], Sinkhorn-Knopp online clustering is used to cluster surgical semantic states onto a set of centroids, providing a **stable, balanced semantic state space** for the four-state classification of [[State-Change Learning]] and the centroid transition matrix of ActDyn. It ensures that the state centroids do not degenerate, making "future state change" a well-defined target that can be supervised by [[Teacher-Student Distillation]].

## Variants / Lineage

- **SwAV online clustering**: the original usage (Caron et al.), for self-supervised representation learning.
- **Centering in DINO/iBOT**: a related family of balancing techniques.
- **Surgical semantic state clustering**: the specific application in [[SurgFUTR]].

## vs.

- **vs. K-means**: K-means uses hard assignment and is offline; Sinkhorn-Knopp uses soft assignment, is online, and imposes an intra-batch balancing constraint.
- **vs. [[Contrastive Learning]] (InfoNCE)**: contrastive learning requires negative samples; SwAV clustering uses prototype assignment to avoid explicit negatives.

## Related

- [[State-Change Learning]]
- [[Teacher-Student Distillation]]
- [[SurgFUTR]]
- [[Contrastive Learning]]
- [[Nicolas Padoy]]

## Appears in

- [[SurgFUTR]]
