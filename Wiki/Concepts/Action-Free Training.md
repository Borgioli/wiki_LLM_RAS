---
type: concept
aliases:
  - Action-Free Training
  - Action-Free Learning
  - Action-Free World Model
  - Latent Action Inference
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-11-20
sources: 4
---

**Action-Free Training** refers to the paradigm of training dynamics models or world models using only **raw video without action annotations** (no kinematic or control signals): the model **infers a latent action** from adjacent frames and then uses this latent action to drive future-frame prediction. Proposed and popularized by [[Genie]], its core value lies in turning massive amounts of unlabeled video (surgical recordings, internet video) into trainable world model data.

## Why It Matters

The surgical domain has almost no large-scale paired data of "video + synchronized robot actions" -- the vast majority is pure endoscopic video such as [[SurgToolLoc Dataset]]. The action-free paradigm enables work such as [[SurgWM (Surgical Vision World Model)]] to learn controllable latent actions from video without kinematic annotations, making it a core enabling technology for surgical world models. The price is that latent actions are not aligned with the real control space: they must be inferred by a [[Latent Action Model]], or aligned back to real kinematics afterwards with an [[Inverse Dynamics Model (IDM)]] (as in [[Cosmos-H-Surgical]]).

## Variants / Lineage

- **[[Genie]]**: the foundational work, a three-stage design of VQ tokenizer + [[Latent Action Model]] + dynamics.
- **[[SurgWM (Surgical Vision World Model)]]**: the first to transfer the action-free latent action paradigm to the surgical domain.
- **Post-hoc IDM alignment route**: [[Cosmos-H-Surgical]] first generates video without actions, then uses an [[Inverse Dynamics Model (IDM)]] to back out pseudo-kinematics, yielding executable actions.

## vs.

- **vs. action-conditioned world model ([[Dreamer]])**: Dreamer already has ground-truth action labels at training time; action-free methods must infer latent actions themselves.
- **vs. [[Behavior Cloning]]**: BC requires paired (obs, action) supervision; action-free training needs no action supervision at all.

## Related

- [[Genie]]
- [[Latent Action Model]]
- [[World Model]]
- [[Inverse Dynamics Model (IDM)]]
- [[SurgWM (Surgical Vision World Model)]]
- [[Cosmos-H-Surgical]]
- [[Imitation Learning]]

## Appears in

- [[Surgical Vision World Model (SurgWM)]]
- [[World Action Models - A Survey]] (§7.5 "what grounds abstract action": learning from action-free video using latent action / flow)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] (learns transferable continuous latent actions from surgical video without action labels; its self-reported limitation is that it cannot speak to performance when real actions are available)
