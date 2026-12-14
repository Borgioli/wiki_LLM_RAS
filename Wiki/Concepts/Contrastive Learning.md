---
type: concept
aliases:
  - Contrastive Self-Supervised Learning
  - Self-Supervised Contrastive Learning
domains: [LLM & Deep Learning]
tags:
  - concept
  - contrastive-learning
  - self-supervised
  - representation-learning
updated: 2026-11-02
sources: 9
---

# Contrastive Learning

A self-supervised method that learns representations by constructing **positive pairs** (different views/augmentations of the same instance) and **negative pairs** (different instances): it pulls the encodings of positives closer together and pushes the encodings of negatives farther apart. It learns high-quality visual or multimodal representations without human labels, and is one of the mainstream paradigms of self-supervised representation learning.

## Why It Matters

- Representative works such as SimCLR, MoCo, and CLIP have shown that contrastive learning can approach or even surpass supervised pretraining on benchmarks such as ImageNet.
- **CLIP** extended contrastive learning to vision-language pairs and became the backbone pretraining approach for embodied models such as [[Vision-Language-Action Model (VLA)]].
- In robotics: contrastive representations are used for visual reward learning and object state encoding, reducing the dependence on labeled data.


## Prerequisites

- [[Self-Supervised Learning]] → [[Embedding]] → (this concept)

[[Embedding]] is an often-skipped prerequisite: the contrastive loss acts directly on the **distance/similarity between vectors**, pulling positives closer and pushing negatives apart. Without the premise that "geometric proximity corresponds to semantic relatedness", "pulling closer" and "pushing apart" have nothing to optimize.

## Variants / Lineage

- **SimCLR**: large batch + data augmentation + MLP projection head; simple and efficient.
- **MoCo / MoCo v2/v3**: a momentum encoder maintains a queue of negatives, reducing memory requirements.
- **BYOL / SimSiam**: no negatives; an asymmetric network architecture prevents representation collapse.
- **CLIP**: cross-modal (image-text) contrast, pretrained on internet-scale data.
- **Graph contrastive learning**: combined with [[Graph Neural Networks (GNN)]] to learn contrastive representations of graph structures.
- **Supervised Contrastive (SupCon) + simulation correspondence**: one anchor can have multiple positives. [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation|Instant-Fold]] uses simulated particle identity to determine positives and Gaussian confidence to determine weights (soft SupCon), and contrasts only in the forward direction (source→target), because self-occlusion during folding produces many-to-one mappings, and bidirectional averaging would introduce conflicting gradients.

## vs. Adjacent Concepts

| Concept | Difference |
|---|---|
| [[Generative Adversarial Network (GAN)]] | A GAN learns the generative distribution, while contrastive learning learns discriminative representations; both can be unsupervised, but their objectives differ |
| [[RLHF]] | RLHF trains a reward model by contrasting human preferences, but what it optimizes is a language policy rather than visual representations |
| [[Imitation Learning]] | IL learns behavior from demonstrations, while contrastive learning learns features; the two can be combined (contrastive representations + BC) |
| [[Post-Training]] | Contrastive learning often serves as a pretraining stage; Post-Training refers to the alignment/fine-tuning that follows the foundation model |

## Related

- [[Vision-Language-Action Model (VLA)]]
- [[Imitation Learning]]
- [[Graph Neural Networks (GNN)]]
- [[Generative Adversarial Network (GAN)]]
- [[Sim-to-Real Transfer]]
- [[Large Language Model]]
- [[Transformer]]
- [[CLIP]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Representation Collapse]]
- [[Vision Transformer (ViT)]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[Vision-Language Model (VLM)]]
- [[Yann LeCun]]
- [[Embedding]]

## Appears in

- [[G-DOOM - Learning Latent Graph Dynamics]]
- [[Proving and Improving the PRH with JEPAs]] -- extends the augmentation graph analysis from "classes" to "world states" (Thm 4), and reads the next-token log-partition as playing the role of the uniformity term in contrastive learning.
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] -- soft SupCon, with positives derived from FleX particle identity: turns a frozen DINOv3 into an encoder that is temporally consistent under large cloth deformations
- [[QE Neural Networks - Week 4]] -- ECE/CS 559 Fall 2026, Week 4: representation learning (contrastive learning / transfer / CLIP)

## Next

- [[CLIP]] -- pushes it to cross-modal and internet scale; still the visual front end of mainstream VLMs today.
- [[Representation Collapse]] -- negatives are precisely the **first** solution for preventing collapse; the whole point of the BYOL / SimSiam branch is to prove that negatives can be dispensed with.
- [[Embedding]] -- modern sentence/document-level embedding models are trained directly on retrieval data using contrastive learning.
