---
type: source
aliases:
  - ACT-ALOHA Source Card
  - ACT-ALOHA
  - Bimanual Manipulation
domains: [Surgery Robotics]
source_path: "[[Notes_Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ACT - ALOHA)]]"
authors: Tony Z. Zhao, Vikash Kumar, Sergey Levine, Chelsea Finn
venue: RSS 2023
date: 2023-04-23
tags: [act, aloha, action-chunking, CVAE, bimanual, imitation-learning, plwm-background]
updated: 2026-06-16
---
## TL;DR

ALOHA (**< $20k** full system, fully open-source bimanual teleoperation: follower 2×ViperX + leader 2×WidowX, joint-space leader-follower mapping, 4×RGB@50Hz) combined with ACT (Action Chunking with Transformers, a CVAE policy) learns 6 millimeter-level fine manipulation tasks from about 50 human demonstrations (10–20 minutes), with success rates of 80–90%. **Action chunking** predicts the **target joint positions** for the next k steps at each query, then outputs a weighted average via temporal ensembling, which divides the effective horizon by k and mitigates compounding error. It is important prehistory for the action-head design of later VLAs such as π₀ / RDT-1B; surgical IL (SRT / SRT-H, etc.) inherits the chunk + transformer policy idea in its low-level policy.

## Key contributions / claims

- Action chunking + temporal ensembling (query at every step + exponential weighting `w_i=exp(−m·i)`, mainly benefiting parametric methods) is a structural means of tackling compounding error, with no need for DAgger online correction
- The CVAE style latent z absorbs the multimodality/noise in demonstrations; at deployment z=0, the prior mean; the reconstruction loss in the main text is **L1** (the MSE in the pseudocode is shorthand)
- ~80M parameters, trained from scratch per task (no pretraining), 5h on a single GPU, 0.01s inference — **for narrow tasks, structure > scale**
- ALOHA is fully open-source (hardware BOM + 3D-printed parts + code), spawning the whole Mobile ALOHA / ALOHA 2 research line

## Related entities and concepts

- Entities: [[Stanford University]] · [[Tony Z. Zhao]] · [[Chelsea Finn]] · [[Sergey Levine]] · [[UC Berkeley]]
- Concepts: [[Action Chunking]] · [[Imitation Learning]] · [[Behavioral Cloning]] · [[CVAE]] · [[Transformer Policy]] · [[Bimanual Manipulation]]
- [[Variational Autoencoder (VAE)]]

## Related sources

- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]] — a **nearly concurrent** (arXiv 2303 vs ACT 2304) contrasting approach: CVAE chunking + temporal ensembling vs iterative denoising + receding horizon; when multimodality is strong, the latter can avoid "averaging across modes"
- [[DAgger - Imitation Learning via Dataset Aggregation]] — compressing T through action chunking is a different solution to the DAgger problem
- [[Notes - Predictive Latent World Models]]

> See the original for details; local PDF [[Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ACT - ALOHA).pdf]]
