---
type: concept
aliases:
  - Representation Learning
domains:
  - LLM & Deep Learning
  - Robotics
tags: []
updated: 2026-11-02
sources: 10
---

**Representation Learning** refers to letting a model automatically learn useful intermediate representations (features / embeddings / latent state) from raw data, so that downstream tasks become easier to solve, instead of relying on hand-crafted feature engineering. A good representation is usually more **compact** (low-dimensional), **transferable** (reusable across tasks), and **disentangles** the true factors of variation in the data.

## Why It Matters

The power of modern deep learning essentially comes from representation learning: [[Convolutional Neural Network]] learns hierarchical visual features, [[Transformer]] learns context-dependent token representations, and [[Foundation Model]] compresses massive amounts of data into reusable general-purpose representations. It is also the foundation of [[World Model]] and [[Vision-Language-Action Model (VLA)]] - both perform prediction / decision-making in a learned latent space rather than on raw pixels.

**Counterfactual**: without representation learning, if one learned end-to-end by brute force directly on high-dimensional raw inputs (pixels / joint streams), sample efficiency would collapse and generalization would be close to zero - [[World Model]] could not perform imagination rollouts in a compact latent, and paradigms of "predicting in latent space" such as [[Recurrent State Space Model (RSSM)]] / JEPA would not work at all.

## Prerequisites

[[Deep Learning]] → [[Backpropagation]] → (Representation Learning)

—— Representations are the products of the hidden layers of a neural network, shaped by the task objective / self-supervised objective through end-to-end gradients ([[Backpropagation]]); only after understanding how a deep net is trained can one talk about "what representation it has learned".

## Variants / Lineage

- **Supervised representations**: intermediate-layer features from tasks such as classification / detection (e.g., backbone features pretrained on ImageNet).
- **[[Contrastive Learning]]**: pulls positive sample pairs together / pushes negative ones apart to learn discriminative representations (the SimCLR / MoCo / CLIP line of thinking).
- **Self-supervised predictive**: learns representations through pretext tasks (masked reconstruction, next-frame / next-token prediction); [[V-JEPA 2]] predicts in *feature space* rather than pixel space, and is the paradigm favored for robot world models.
- **Generative / latent variable**: autoencoder / [[CVAE]] / VAE compresses data into a latent and then reconstructs it.
- **Large-scale pretrained representations**: [[Foundation Model]] pushes representation learning to internet scale, producing general-purpose embeddings that downstream tasks can reuse directly.

## vs.

- **vs. [[Foundation Model]]**: a Foundation Model is the engineering product of "large-scale representation learning" (a large model that outputs reusable representations); Representation Learning is the goal and methodology behind it.
- **vs. feature engineering**: the latter relies on humans designing features by hand; representation learning lets features be learned from data - this is the core paradigm shift of deep learning relative to traditional ML.
- **vs. [[Inverse Dynamics Model (IDM)]]**: IDM is one concrete means of learning representations as a by-product, using "inferring the action backwards" as a pretext task, rather than representation learning itself.

## Related

- [[Deep Learning]]
- [[Backpropagation]]
- [[Contrastive Learning]]
- [[Foundation Model]]
- [[Convolutional Neural Network]]
- [[Transformer]]
- [[CVAE]]
- [[World Model]]
- [[Recurrent State Space Model (RSSM)]]
- [[V-JEPA 2]]
- [[CLIP]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Object-Centric Representation]]
- [[Representation Collapse]]
- [[Vision Transformer (ViT)]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[Yann LeCun]]
- [[Embedding]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[World Action Models - A Survey]] (the feature category of the predictive substrate Φ is precisely learned representations, e.g., JEPA feature-space prediction)
- [[Overthink Ep066 - Smell with Benjamin Young]]
- [[Proving and Improving the PRH with JEPAs]] —— Changes the question from "what does one encoder learn" to "what is the relationship between the things learned by multiple independent encoders": the choice of positive sample pairs determines whether a representation belongs to the world or to the modality (see [[Platonic Representation Hypothesis]]).

## Next

- [[Foundation Model]] —— Pushing representation learning to internet scale, so that representations learned once can be reused everywhere, is the most natural next step along this line.
