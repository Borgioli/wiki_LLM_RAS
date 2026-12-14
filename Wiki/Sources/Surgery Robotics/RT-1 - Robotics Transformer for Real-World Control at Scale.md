---
type: source
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_RT-1 - Robotics Transformer for Real-World Control at Scale]]"
authors: Anthony Brohan, Noah Brown, Justice Carbajal, Yevgen Chebotar, Chelsea Finn, Karol Hausman, Sergey Levine, et al. (40+, Robotics at Google / Everyday Robots)
venue: arXiv 2212.06817 (later published at RSS 2023)
date: 2022-12-13
tags: [vla, vla-foundations, plwm-background, action-tokenization, imitation-learning, milestone-paper]
updated: 2026-07-23
aliases: [RT-1 Paper, Robotics Transformer 1]
---
## TL;DR

The **starting point** of the VLA lineage: one of the earliest works to systematically carry the CV/NLP scaling paradigm of "big data + high-capacity Transformer" over to real-robot control. 13 Everyday Robots collected about 130k teleoperated demonstrations covering 700+ language instructions, used to train a decoder-only Transformer policy with only 35M parameters -- taking a history of 6 image frames + a language instruction as input, it outputs **discretized action tokens**. It points to two things that are crucial for later VLAs and surgical world models: a policy can soak up heterogeneous data (from simulation / other robots) like a "sponge" with essentially no performance drop, and even with gains; and **data diversity matters more than data quantity**.

## Key Contributions / Claims

- One of the earliest works to show that a single Transformer policy can absorb several hundred real-robot tasks and generalize zero-shot to new instruction combinations (seen 97% / unseen 76%, Gato 52%).
- **Action tokenization**: each dimension of the 11-dimensional action is discretized into 256 bins and trained as classification with cross-entropy -- this is the pivot of the entire "actions as tokens" VLA lineage, leading directly to RT-2.
- A four-part architecture: FiLM-EfficientNet (image tokenizer with early language fusion) → TokenLearner (81→8 compression) → decoder-only Transformer → action tokenization; latency is cut to enable 3 Hz real-time control (inference ~15ms).
- **Policy = data sponge**: mixing in 518k simulated trajectories causes no performance drop on the original tasks and large gains on cross-source tasks; mixing in Kuka data doubles bin-picking performance -- this is the earliest empirical foundation for the "world model generates data to feed the policy" (DreamGen / Cosmos-H) route.

## Related

- Entities: [[RT-1]] · [[Google DeepMind]] · [[Open X-Embodiment]] · [[Chelsea Finn]] · [[Sergey Levine]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Action Tokenization]] · [[Imitation Learning]] · [[Transformer]]

## Related sources

- VLA lineage (next papers): [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] → [[OpenVLA - An Open-Source Vision-Language-Action Model]] → [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] → [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]]
- Surgical deployment endpoint: [[Cosmos-H-Surgical]] · parent paradigm [[DreamGen - Video World Models for Robot Learning]]
- Roadmap / surveys: [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]

> See the original paper for details. Ingested at the draft stage; refresh as needed after freeze.
