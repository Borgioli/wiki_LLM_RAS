---
type: entity
category: system
aliases: [AdaWorld, AdaWorld (Adaptable World Models), Adaptive World Model]
domains: [Robotics]
tags: [world-model, latent-action, continuous-latent-action, action-transfer]
updated: 2026-11-20
sources: 2
---

**AdaWorld** (Gao, Zhou, Du, Zhang, Gan; arXiv:2503.18938, 2025) is an adaptable world model that uses **continuous latent actions** as its interface: it first learns a continuous [[Latent Action Model]] from unlabeled video, then trains an autoregressive dynamics model conditioned on the latent actions, with the goal of transferring the learned actions to new scenes (natural video and video game domains).

## Key facts

- **LAM**: continuous latent actions (VAE objective with a β term); the encoder sees the previous and current frames, and the decoder reconstructs the current frame from the previous frame plus the action. This differs from the discrete codebook of [[Genie]].
- **Dynamics**: frame-by-frame autoregression, conditioned on its own generated frames, so error accumulates in long-horizon prediction.
- **Evaluation**: cross-scene action transfer, using metrics such as ECS (embedding cosine similarity).
- In the surgical domain it is regarded as "currently the only framework that studies world model transferability", and it is the main baseline and direct starting point of [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]].

## Related

- [[Latent Action Model]] · [[Genie]] · [[World Model]] · [[Action-Free Training]]

## Appears in

- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer]] -- main baseline; SurgTransfer modifies its LAM decoder to start from the first frame only and replaces the autoregressive dynamics with Stable Video Diffusion, lowering transfer CD-FVD by 58% on SurgToolLoc and by 69% on PitVis.
- [[CLAW - Continuous Latent Action World Models]] -- comparison baseline on VP2 (the CLAW card notes that its numbers are copied from the original AdaWorld paper).
