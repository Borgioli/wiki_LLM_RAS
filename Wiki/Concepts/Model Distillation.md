---
type: concept
aliases:
  - Model Compression by Distillation
  - Knowledge Distillation
  - Distillation
domains:
  - LLM & Deep Learning
  - Robotics
  - Surgery Robotics
tags:
  - concept
  - compression
  - training
  - inference-efficiency
updated: 2026-10-25
sources: 13
---

# Model Distillation

**Model distillation**: use the outputs of a trained **teacher model** (rather than only the dataset labels) to supervise a smaller/faster **student model**, so that the student approximates the teacher's behavior at far lower cost. The teacher provides a richer signal than one-hot labels: the full output distribution, intermediate representations, or (in generative models) denoising trajectories.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: at training time you can pile on capacity regardless of cost, but at deployment you face hard constraints on latency, GPU memory and power. Distillation decouples these two stages: **use a large model to learn "what is correct", and let a small model take on "actually producing it in real time"**.
- **What happens if it disappears** (counterfactual): every system that "works at the research stage but cannot run at the deployment stage" would be stuck in the lab. The most direct example in this vault is [[Cosmos-H-Dreams]]: without distillation, the surgical world model could only stay at ~10 fps offline rollouts, and the qualitative leap to "an environment that a human can manipulate in real time" would not happen.

## Prerequisites

- [[Transformer]] / [[Latent Video Diffusion]] (depending on the specific field) → [[Teacher-Student Distillation]] → (this concept)

## Variants / Lineage

| Variant | What the teacher provides | Instance in this vault |
|---|---|---|
| **Response distillation** (classic KD) | Softened output distribution | — |
| **Feature/intermediate representation distillation** | Hidden-layer representations | — |
| **Trajectory distillation** (diffusion/flow models) | Full denoising trajectory → student reproduces it in few steps | The causal warmup stage of [[Cosmos-H-Dreams]] |
| **Step distillation** | Compresses N-step sampling into K steps | Cosmos3-Super in [[Cosmos 3 Edge]]: 50 steps → **4 steps**, with classifier-free guidance removed, up to **25×** speedup with almost no quality loss |
| **[[Self-Forcing Distillation]]** | Distribution-matching supervision on **student self-generated context** | The second stage of [[Cosmos-H-Dreams]] |
| **Consistency distillation** | Requires **endpoint predictions to agree** between adjacent flow times | [[VPP2]]: compresses a chunk-level video model into a **single-step** generator (directly samples $s'=1$ with probability 0.5 to emphasize single-step) |
| **Distribution matching distillation (DMD / DMD2)** | Uses the **distribution difference** between a frozen teacher and a trainable student-distribution denoiser under the same conditions as the gradient | The four-step causal student of [[SurgCast]] (asymmetric DMD2 + Self-Forcing self-generated history, with 5 auxiliary denoiser updates per generator update) |

## vs.

| Concept | Difference |
|---|---|
| [[Quantization]] | Quantization changes **numerical precision** and does not change where the model's behavior comes from; distillation changes **parameters and capacity** and requires retraining |
| [[Self-Forcing Distillation]] | A special case of distillation: the key difference is that the **input distribution is produced by the student itself**, not given by the teacher |
| [[Privileged Learning]] | The teacher has **privileged information** that the student cannot see (ground-truth state in simulation); in general distillation the teacher and student see the same input and differ only in capacity |
| [[Inverse Dynamics Model (IDM)]] | IDM is a functional module that infers actions backward, not a means of compression; however, the two often appear together in world-model pipelines, so do not confuse them |

## Related

- [[Self-Forcing Distillation]] · [[Teacher-Student Distillation]] · [[Privileged Learning]]
- [[Cosmos-H-Dreams]] · [[Cosmos 3 Edge]]
- [[Latent Video Diffusion]] · [[Flow Matching]]
- [[World Model]]
- [[Data Filtering]]
- [[Synthetic Data]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Layer Skipping]]
- [[RL Post-Training (for VLA)]]
- [[Token Pruning]]

## Appears in

- [[Cosmos-H-Dreams]] — two-stage teacher→student distillation deserves half the credit for making it real-time (the other half is FlashDreams inference optimization)
- [[Cosmos 3 Edge]] — step-distilled Cosmos3-Super (50→4 steps, ~25×)
- [[VPP2]] — consistency distillation compresses the multi-step sampling of an 8-second chunk into a single step (≈0.12 s), which is half of its 0.22 s/chunk latency budget
- [[SurgCast]] — four-step causal student with DMD2 + Self-Forcing; ⭐ the evidential point is that the "**structural control interface can survive distillation**", not the distillation itself
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]] — **policy distillation (continuous actions)**: teacher and student are both diagonal Gaussians ⟹ the divergences can be computed in closed form; the region where the Hessian of JD = FKL + RKL is positive definite strictly contains that of FKL (local convexity, not a convergence guarantee)
- [[A Fix for Softmax and Cross-Entropy]] — in soft-target distillation / KL regularization, when "teacher and student are almost equal" (late in distillation, or when initialized from the teacher) the gradient is dominated by rounding noise; provides a drop-in fix in log space

## Next

- [[Self-Forcing Distillation]] —— when the model being distilled is **autoregressive**, ordinary distillation is not enough; that page explains why.
- [[Quantization]] —— another, orthogonal route on the deployment side; the two are often used together (e.g. the NVFP4 variant of [[Nemotron 3 Embed]]).
