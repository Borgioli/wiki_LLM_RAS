---
type: source
domains: [Robotics]
source_path: "[[Notes_La-JEPA - Compact Robot Policies with Latent World Modeling]]"
url: https://arxiv.org/abs/2611.08156
authors: Mateo Clémente, George Z. Xue, Amin Abyaneh, Liheng Ma, Rui Heng Yang, Tongtong Cao, Zhanguang Zhang, Yingxue Zhang
venue: preprint; arXiv 2611.08156v1 (30 pages)
date: 2026-11-05
tags: [world-action-model, jepa, v-jepa, flow-matching, compact-policy, libero-plus, robotwin, huawei]
updated: 2026-11-08
aliases: [La-JEPA, Latent Action JEPA]
---
> In-depth notes: [[Notes_La-JEPA - Compact Robot Policies with Latent World Modeling]] · PDF: [[La-JEPA - Compact Robot Policies with Latent World Modeling.pdf]] · Code: github.com/mt-clemente/lajepa

## TL;DR

A compact [[World Action Model (WAM)|world action model]] from Huawei (including interns from the University of Toronto, McGill, and Mila).
- **Architecture**: vision uses frozen [[V-JEPA 2]].1 ViT-L features, and language uses a frozen FLAN-T5. On top of these, two [[Diffusion Transformer (DiT)|DiTs]] are trained from scratch and use [[Flow Matching|flow matching]] to jointly learn "features of the next 32 frames" and "action chunks".
- **Only actions are computed at inference**: the attention mask prevents action tokens from seeing future tokens, so the entire future branch can be discarded at inference and only actions are computed.
- **Results**:
  - Within the category of "policies without embodied pretraining", it is the best on both [[RoboTwin]] 2.0 and [[LIBERO]]-Plus with corrected instructions;
  - 0.10–1.14 B trainable parameters, with the S tier about 5 times faster than Fast-WAM;
  - Its average success rate on four [[Franka Panda]] real-robot tasks is comparable to that of [[π₀ (pi-0)|π0.5]].

## Key Contributions / Claims

- **An architecture designed for control, not inherited from generative models**: it needs no pretrained generative policy backbone, yet is better and faster than much larger policies.
- **Two findings from the design study**:
  - [[JEPA (Joint Embedding Predictive Architecture)|JEPA]] features are better than video VAE latents, with the gap most pronounced in out-of-distribution scenes;
  - Even if future prediction is skipped at inference, how the future is predicted during training still noticeably affects the policy.
- **Evaluation audit**: the official LIBERO-Plus evaluator spliced perturbation parameters into the instructions of 8,493 of the 10,030 variants. After correction, Fast-WAM's score rose by 19.3 percentage points; the authors re-evaluated several open-source baselines with the corrected instructions (see [[Benchmark Contamination]]).
- ⚠️ All "best" conclusions are limited to the category of "policies without embodied pretraining" and cannot be used for direct comparison with models that have embodied pretraining.

## Related Concepts and Entities

- Concepts: [[World Action Model (WAM)]] · [[World Model]] · [[JEPA (Joint Embedding Predictive Architecture)]] · [[Vision-Language-Action Model (VLA)]] · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Action Chunking]] · [[Benchmark Contamination]]
- Entities: [[V-JEPA 2]] · [[RoboTwin]] · [[LIBERO]] · [[Franka Panda]] · [[π₀ (pi-0)]]

## Related sources

- [[LeWorldModel (LeWM)]] · [[RoboJEPA (Scaling Robotic Latent World Models)]]: both belong to the same branch of JEPA latent-space world models.
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] · [[Rollback - Experience Backtracking in World Models|Rollback]]: concurrent work on video world models with different research directions: one does action conditioning, the other uses world models to improve policies.
- [[AW-0 - Agentic World Action Models|AW-0]]: also a WAM on RoboTwin 2.0, taking the scale-up + program-flow route
- [[CLAW - Continuous Latent Action World Models|CLAW]]: a world model with unsupervised continuous latent actions + adversarial regularization
