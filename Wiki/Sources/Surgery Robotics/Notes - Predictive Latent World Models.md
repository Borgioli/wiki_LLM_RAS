---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Predictive Latent Models of Deformable Surgical Field Dynamics]]"
authors: (compiled, research synthesis)
venue: Internal synthesis note
date: 2026-05-03
tags: []
updated: 2026-07-28
aliases: [Predictive Latent Models of Deformable Surgical Field Dynamics, PLWM Survey, Predictive Latent World Models]
---
## TL;DR

A systematic survey of the field of "predictive latent models of deformable surgical field dynamics", dividing current methods into three families: (A) pixel-level latent video world models (SurgWM, Cosmos-H-Surgical, Suturing WM, SurgFUTR), (B) control-oriented latent dynamics (G-DOOM, RopeDreamer, Real-to-Sim DOM), and (C) deformable 3D scene reconstruction ([[SurgicalGaussian]], the 4D-GS series). It points out that the combination of 4D-GS + RSSM as an observation space has not yet been published.

> ⚠️ Contradiction: this page places [[SurgFUTR]] in (A) pixel-level latent video world models, but [[SurgFUTR]] itself is defined as a "state-change classification / surgical future semantic prediction" framework that does not generate pixels -- it is closer to the anticipation/state-change family, not a pixel-level video WM.

## Key Contributions / Claims

- Systematically lays out how surgical autonomy depends on "forward prediction" capability: the nonlinear deformation of soft tissue means that classical FEM/PBD cannot run in the loop in real time
- Summarizes four major open problems: scarcity of action annotations, missing force/contact prediction, the gap in closed-loop deployment evaluation, and long-horizon temporal consistency
- Local PDFs of 7 core papers have been downloaded (LR-MPC is missing due to a paywall)

## Involves

- Entities: [[NVIDIA]] · [[Johns Hopkins University]] · [[UC San Diego]] · [[SurgicalGaussian]]
- Concepts: [[World Model]] · [[Recurrent State Space Model (RSSM)]] · [[Deformable Object Manipulation]] · [[Latent Dynamics]] · [[4D Gaussian Splatting]] · [[Inverse Dynamics Model (IDM)]] · [[Position-Based Dynamics (PBD)]]

## Related sources

- [[Cosmos-H-Surgical]] · [[Surgical Vision World Model (SurgWM)]] · [[Towards Suturing World Models]] · [[SurgFUTR]] · [[G-DOOM - Learning Latent Graph Dynamics]] · [[RopeDreamer]] · [[Real-to-Sim Deformable Object Manipulation]]

> See the original text for details.
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]] -- the branch combining a physics backbone with a learned residual: differentiable MPM + feed-forward per-particle material inference + grid velocity residual (CoRL 2026)
