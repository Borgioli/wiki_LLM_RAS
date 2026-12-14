---
type: concept
aliases:
  - LAM
  - Latent Action Model (LAM)
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-11-20
sources: 13
---

**Latent Action Model (LAM)** is the module in [[Action-Free Training]] responsible for "inferring latent actions from adjacent frames". It takes a clip of video frames as input and encodes a **discrete latent action token** (usually via vector quantization), such that the dynamics model can reconstruct/predict the next frame conditioned on that token, i.e., it compresses inter-frame changes into a small number of controllable action codes. It originates from [[Genie]] and is the source of controllability for action-free world models.

## Why It Matters

LAM gives unlabeled video "controllability": in [[SurgWM (Surgical Vision World Model)]], just 12 latent action tokens are enough to produce a controllable difference of about 2 dB PSNR in generated endoscopic video, demonstrating that the latent actions do capture meaningful motion directions. It decouples "understanding what action occurred in the video" from "predicting what will happen", and is the key to controllable generation in the action-free paradigm.


## Prerequisites

- [[VQ-VAE]] → [[Latent Dynamics]] → (this concept)

[[VQ-VAE]] provides the quantization mechanism and [[Latent Dynamics]] provides the framework of "predicting the future in latent space"; what LAM fills in is **the variable skipped in between**: unlabeled video has no action labels, so it learns its own discrete action codebook from the differences between adjacent frames. Without either prerequisite, one will misread it as just another tokenizer.

## Variants / Lineage

- **[[Genie]] LAM**: ST-Transformer encoding + [[VQ-VAE]]-style quantization to obtain a discrete action codebook.
- **[[SurgWM (Surgical Vision World Model)]] LAM**: 12-token latent actions for the surgical domain, paired with [[MaskGIT]] dynamics.
- **Continuous latent action**: some works use continuous latent variables instead of a discrete codebook.
- **[[AdaWorld]] continuous LAM**: continuous latent actions with a VAE objective; the decoder reconstructs the current frame from the previous frame + action, with cross-scene transfer as the main selling point.
- **Multi-step LAM** ([[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]]): the encoder reads a causal video prefix, the decoder sees only the first frame, and the per-frame actions must compose into the cumulative change relative to the starting point; when the LAM context goes from 2 → 16, transfer CD-FVD drops from about 201 → 125.

## vs.

- **vs. [[Inverse Dynamics Model (IDM)]]**: IDM infers **real physical actions/kinematics** (supervised alignment); LAM infers **self-learned abstract latent actions**, which are not guaranteed to correspond to the real control space.
- **vs. [[VQ-VAE]] tokenizer**: a tokenizer quantizes **appearance/content**, whereas LAM quantizes **inter-frame changes (actions)**.

## Related

- [[Genie]]
- [[Action-Free Training]]
- [[VQ-VAE]]
- [[MaskGIT]]
- [[Inverse Dynamics Model (IDM)]]
- [[World Model]]
- [[SurgWM (Surgical Vision World Model)]]
- [[DreamDojo]]
- [[Egocentric Video]]
- [[Executability Gap]]
- [[Motion Retargeting]]
- [[Self-Supervised Learning]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[Genie - Generative Interactive Environments]] (where LAM was proposed: |A|=8 discrete actions inferred without supervision from adjacent frames, discarded at inference and replaced by user input)
- [[DreamGen - Video World Models for Robot Learning]] (the LAPA back-labeling route, a close relative of Genie LAM on robots)
- [[Surgical Vision World Model (SurgWM)]]
- [[World Action Models - A Survey]] (the category of compact learned latent action representations for action coupling, `d_z ≪ d_a`)
- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (LAPA/VQ-VAE learns cross-embodiment latent actions from unlabeled video)
- [[CLAW - Continuous Latent Action World Models|CLAW]] (UChicago + TTIC 2026-06: continuous 32-dimensional latent actions + a gradient-reversal adversarial pathway in place of the VQ bottleneck; Crafter planning 68.33 %, 26.67 % with the adversarial term removed)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] (follow-up work by the SurgWM group, 2026-11: **multi-step LAM**, where the decoder starts from the first frame only and uses the action prefix to jointly reconstruct subsequent frames; paired with SVD multi-frame dynamics for cross-scene action transfer. ⚠️ Under autoregressive dynamics, swapping the LAM yields very little gain, and cycle consistency actually gets worse)

## Next

- [[Inverse Dynamics Model (IDM)]] —— **essential to read side by side**: IDM infers real physical actions (supervised alignment), while LAM infers self-learned abstract actions that are not guaranteed to correspond to the real control space. This distinction determines whether each can directly drive a robot.
- [[Genie]] —— a representative implementation of action-free controllable generation, and also the origin of the LAM line of work.
- [[Embodiment Gap]] —— whether latent actions can bridge embodiment differences is the question this line of work ultimately has to answer.
