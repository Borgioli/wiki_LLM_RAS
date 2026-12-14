---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_02_jepa_world_modeling_claude]]"
authors: Heejeong Nam, Lucas Maes
venue: Stanford CS25 (Transformers United)
date: 2026-04-06
tags: [course, world-model, jepa, self-supervised, planning]
updated: 2026-08-03
---

## TL;DR

CS25 V6 Lecture 2, with two speakers taking turns. The main thread is a converging argument for the JEPA line: **prediction should be done in latent space rather than pixel space** (lighting and texture are task-irrelevant, so modeling them wastes capacity), at the cost that collapse becomes the fundamental threat. The whole lecture thus turns into a history of "how to prevent collapse": V-JEPA uses EMA + stop-gradient + masking; DINO-WM simply freezes the encoder (and therefore degenerates into **supervised dynamics learning**); and two new works each offer a cleaner path: Causal JEPA gains causal structure through object-level masking, while LeWorldModel throws away EMA / masking / stop-gradient altogether and keeps only a single regularization term.

## Key contributions / claims

- **A world model must be an action-conditioned simulator** $x_{t+1}=f(x_t,a_t)$: this is the dividing line between it and unconditional video generation or language models. Generative approaches such as Gaia / Genie / Sora / MARBLE model in pixel space and are therefore explicitly placed outside the scope of this lecture.
- **The core contribution of Causal JEPA is object-level masking**: it masks entire slots rather than random patches, forcing the model to infer the state of the masked object from the other objects, and thereby learn the predictive sufficiency of "who affects whom" (influence neighborhood). Patch representations lack semantic alignment and are inherently unable to do this.
- **The permutation equivariance of slots is a nuisance in cross-frame prediction**: object consistency over multi-step prediction is maintained by a bidirectional Transformer + identity tokens established from the initial frame. However, because confounders are allowed, its claim of "causality" cannot recover the true causal graph.
- **LeWorldModel shows that a minimalist JEPA is feasible**: it discards EMA, masking, stop-gradient and pretrained encoders, is trained end to end, runs on a single GPU, and has **only one hyperparameter** (the C-reg strength).
- **The mathematics of C-reg is the Cramér–Wold theorem**: the high-dimensional constraint that "representations must be isotropic Gaussian" cannot be directly optimized in high dimensions, so instead each of a large number of random one-dimensional projections is constrained to be Gaussian. The joint distribution then tends toward an isotropic Gaussian, avoiding degeneracy.
- **The roughly 50× speedup in planning comes from representation width**: the predictor processes only 1 CLS vector, whereas DINO-WM has to ingest 196 patches (ViT-S, 384 dimensions each). This avoids the quadratic complexity of attention and makes online [[Model Predictive Control (MPC)]]-style planning feasible in real time.
- **The "violation of the world model" experiment is the cleanest evidence**: changing colors barely affects the prediction error, whereas teleporting an object makes the error rise sharply, showing that the model has indeed learned to be sensitive to task-relevant features (position) and insensitive to irrelevant ones (color).
- **VLAs and world models solve problems at different levels**: a [[Vision-Language-Action Model (VLA)]] learns the observation-language-action mapping but does not internalize the dynamics of "the consequences of actions"; a world model fills exactly this gap and can in turn serve as an evaluator for VLA policies (the Q&A also raised a System 1/2 analogy: after MPC + world model learn a task, distill it into a fast policy).
- **Four major open gaps**: short planning horizons, only a single time scale (no hierarchical world model), still confined to toy environments, and goals can only be specified with visual goal frames (should move toward language conditioning).

## Related entities and concepts

- Entities: [[V-JEPA 2]] · [[Stanford University]] · [[Meta AI]]
- Concepts: [[World Model]] · [[Latent Dynamics]] · [[Representation Learning]] · [[Contrastive Learning]] · [[Model Predictive Control (MPC)]] · [[Vision-Language-Action Model (VLA)]] · [[Transformer]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Object-Centric Representation]]
- [[Representation Collapse]]
- [[DINO-WM]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Self-Supervised Learning]]
- [[Vision-Language Model (VLM)]]

## Related sources

- Previous lecture: [[CS25 L01 - Transformer Landscape Overview]] (background on self-supervised representation learning, which this lecture builds on)
- Next lecture: [[CS25 L03 - SSM Trade-offs]]
- [[World Models (Ha & Schmidhuber)]] (the starting point of the world model lineage, a classic point of comparison for the generative approach)
- [[DreamerV3 - Mastering Diverse Domains through World Models]] (the other main branch: latent-space imagination + policy learning)
- [[Notes - Predictive Latent World Models]] (the PLWM subtopic of this vault, sharing its origins with JEPA's latent-space prediction)
- [[World Action Models - A Survey]] (views the world model and action model lineages side by side)

> For details, see the original: `source_path`.
