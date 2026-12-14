---
type: concept
aliases:
  - Neural Trajectories
  - Neural Trajectory
  - dreams
  - Dreams
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-23
sources: 2
---

**Neural Trajectory (dream)** is a concept introduced by [[DreamGen - Video World Models for Robot Learning|DreamGen]]: **synthetic video** rolled out by a video [[World Model]] + a **pseudo-action sequence back-labeled** by [[Inverse Dynamics Model (IDM)|IDM]] / [[Latent Action Model|LAPA]], forming (video, action) pairs that can be fed directly into imitation learning. It turns the "world model" from a predictor into a **generator of learnable experience**.

## Why It Matters

The biggest bottleneck in robot learning is the cost of collecting real-robot teleoperation data. Neural trajectories let a world model mass-produce training data "out of nothing": changing the initial frame → environment generalization; changing the verb in the language instruction → behavior generalization. With the WM fine-tuned on only a single pick-and-place dataset, a policy trained purely on dreams can unlock entirely new behaviors. This is the most direct realization of the ultimate PLWM use case, in which the world model **feeds back into the policy**, and it is especially valuable for surgical settings, where real-robot data is extremely expensive. The name echoes the "training inside the dream" of [[World Models (Ha & Schmidhuber)|Ha & Schmidhuber]], but the medium has been upgraded from a low-dimensional latent to photorealistic video.

## Variants / Lineage

- **IDM back-labeling**: train an [[Inverse Dynamics Model (IDM)|IDM]] on real-robot teleoperation data; it outputs in the real action space and supports pure-dream training (the DreamGen default).
- **LAPA / latent action back-labeling**: use a [[Latent Action Model]] to back-label latent pseudo-actions; this is friendly to cross-embodiment use but needs to be paired with decoding.
- **co-training vs solely-on-dream**: mixed training on dream and real-robot data at 1:1 (data augmentation) vs training purely on dreams (generalization).

## vs.

- **vs. the imagination rollout of [[Dreamer]]**: Dreamer's dreams live in an abstract latent space and serve as practice for the RL agent (humans do not need to understand them); a neural trajectory is **video visible to the human eye**, from which real actions are ultimately inferred backward to drive the real robot.
- **vs. synthetic simulation data**: simulation requires hand-building scenes and has a sim-to-real gap; a neural trajectory is photorealistic video, which implicitly mitigates the gap.

## Related

- [[World Model]]
- [[Inverse Dynamics Model (IDM)]]
- [[Latent Action Model]]
- [[Latent Video Diffusion]]
- [[Imitation Learning]]
- [[Sim-to-Real Transfer]]
- [[NVIDIA GEAR]]

## Appears in

- [[DreamGen - Video World Models for Robot Learning]]
