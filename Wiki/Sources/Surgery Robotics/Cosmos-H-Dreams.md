---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Cosmos-H-Dreams]]"
url: https://huggingface.co/blog/nvidia/cosmos-h-dreams
authors: Lukas Zbinden, Javier Gamazo, Mostafa Toloui, Sean Huver (NVIDIA)
venue: Hugging Face Blog (official NVIDIA release post)
date: 2026-07-27
tags: [world-model, real-time, distillation, self-forcing, dVRK, nvidia, policy-evaluation]
updated: 2026-10-16
aliases: [Cosmos-H-Dreams, FlashDreams]
---

## TL;DR

The real-time sequel to [[Cosmos-H-Surgical]]: it distills the bidirectional Cosmos-H-Surgical-Simulator into a **causal few-step student model** (as few as 2 denoising steps per latent frame), served through the **FlashDreams** streaming inference library, raising throughput from the teacher's ~10 fps to **~160 fps** on a **single RTX PRO 6000**. The qualitative leap is that the world model goes from an "offline rollout engine" to a **closed-loop environment that a human or policy can control in real time** — via keyboard (WebRTC), Meta Quest (WebXR), or a directly connected policy. The released checkpoint is specialized for [[dVRK (da Vinci Research Kit)|dVRK]] tabletop suturing.

## Key Contributions / Claims

- **Two-stage distillation**: ① *Causal warmup* — the teacher's denoising trajectories are cached, and the student is initialized from the teacher and imitates them, first learning causal attention + a streaming KV cache; ② *Self-forcing distillation* — the student rolls forward using **context it generated itself**, with a frozen teacher providing distribution-matching supervision, directly targeting error accumulation (exposure bias) during autoregressive deployment.
- **Training data must include failures and OOD** (the most transferable design principle in this post): the teacher was fine-tuned on the JHU dVRK tabletop mixture, explicitly including clips of needle drops, missed needle passes, failed knot tying, etc. — the rationale being that **a simulator used to evaluate policies must be able to reproduce the consequences of bad actions**; a model that has learned only from successful demonstrations cannot serve the evaluation function.
- **Progressive horizon training**: stepped up level by level from 12 frames → 72 frames, with each step initializing the already warmed-up model with pretrained weights, to stabilize long rollouts.
- **Unified 44-dimensional action representation**: the relative EEF translation/rotation/gripper states of the dual-arm dVRK are mapped into this common representation, an interface design for cross-embodiment reuse.
- **FlashDreams**: an accelerated inference library for autoregressive world/video models (streaming KV cache + CUDA Graph capture + model compilation); it deserves the other half of the credit for "real time" and is as important as distillation.
- **Proposes a family of closed-loop benchmarks** (rather than looking only at image quality): tool-tip reaching and pose accuracy · gripper cycle fidelity · idle stability · counterfactual action diversity · long-horizon drift · sim-real consistency of policy outcomes. **This list can itself be used directly as an evaluation design template for surgical world models.**
- Evidence of platform generalization: a collaboration with CMR Surgical + Cambridge Consultants connects it to the **Versius** surgeon console, showing that it is not tied to the dVRK.
- ⚠️ Boundaries explicitly stated by the authors: a research and development platform, **not** a diagnostic system, **not** a substitute for intraoperative imaging, **not** a real-robot controller.

## Involves

- Entities: [[NVIDIA]] · [[dVRK (da Vinci Research Kit)]] · [[Johns Hopkins University]] · [[Open-H-Embodiment]] · [[FlashDreams]] · [[CMR Surgical]] · [[Versius]]
- Concepts: [[Surgical World Models]] · [[World Model]] · [[Self-Forcing Distillation]] · [[Autoregressive Video Generation]] · [[Model Distillation]] · [[Latent Video Diffusion]] · [[Policy Evaluation]] · [[Sim-to-Real Transfer]]

## Related sources

- [[Cosmos-Surg-dVRK]] — the related paper named at the end of this post, and also the **quantitative source** for the principle that "failure data is necessary" (MBE 0.140 vs 0.325); Zbinden / Huver participated in both
- [[Cosmos-H-Surgical]] — **the direct predecessor**. The predecessor established the "world model → IDM → VLA" **data flywheel**, while this work establishes the **real-time evaluation closed loop**; the two form two stages of the same NVIDIA surgical world model line
- [[Notes - Predictive Latent World Models]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] — the PLWM main line; this work is the latest landing point of the "world model as an online evaluation environment" branch
- [[DreamGen - Video World Models for Robot Learning]] — likewise NVIDIA-family work using video world models as data/evaluation engines
- [[SRT-H]] · [[ORBIT-Surgical]] — same platform (dVRK) / toolchain
- [[SurgCast]] — ⭐ the causal student distilled in this post is exactly the "Cosmos-H-Surgical-Simulator (Original Student)" row in SurgCast Table I (SurgCast beats it on all seven metrics); SurgCast's backbone is also initialized from the Cosmos-H DiT. The two pieces complement each other: **this post makes the world model fast, SurgCast makes it controllable**

> ✅ **Clarified (2026-07-28, per the HF model card `nvidia/Cosmos-H-Surgical-Simulator`)**: the **Open-H-Embodiment** mentioned in this post and the **SATA** in the [[Cosmos-H-Surgical]] paper are **two different datasets, corresponding to two artifacts of different scope on the same project line** — the paper used SATA (2,447 curated video clips) for the VLA data flywheel experiments, whereas the **released model** was fine-tuned on [[Open-H-Embodiment]] (~26,500+ demonstrations, 32 datasets, 9 embodiments, ~4.9 million frames). The model card does not mention SATA anywhere. See [[Open-H-Embodiment]] for details.

> For details, see the original: Surgery Robotics/Notes/Notes_Cosmos-H-Dreams.md
