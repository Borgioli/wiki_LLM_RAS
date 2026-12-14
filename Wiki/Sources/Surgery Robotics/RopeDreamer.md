---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_RopeDreamer- A Kinematic Recurrent State Space Model for Dynamics of Flexible Deformable Linear Objects]]"
authors: Tim Missal, Lucas Domingues, Berk Guler, Simon Manschitz, Jan Peters, Paula Dornhofer Paro Costa
venue: arXiv preprint (under submission)
date: 2026-04-30
tags: [world-model, deformable-linear-objects, rssm, quaternion, suture]
updated: 2026-06-25
aliases: [RopeDreamer]
---
## TL;DR

RSSM + Quaternionic Kinematic Chain for latent dynamics prediction of deformable linear objects (DLOs: ropes/threads/cables). The rope is represented as "base segment position + L-1 relative quaternion rotations", which structurally guarantees constant link length and avoids non-physical stretching. Combined with a dual-decoder (reconstruction + prediction) and a stochastic latent space, it reduces RMSE by 40.52% relative to the SOTA baseline GA-Net in 50-step open-loop prediction and improves inference speed by 31.17% (0.53 ms). The physical characteristics of DLOs are almost identical to those of sutures, making this one of the most natural backbone candidates for surgical suturing autonomy.

## Key Contributions / Claims

- The quaternion kinematic chain representation hard-constrains link length, eliminating stretching artifacts
- RSSM scales to 70-segment high-dimensional DLOs, the first validation of RSSM's usability for this kind of task
- The dual-decoder decouples understanding of the current state from prediction of the future
- Uses Gauss code to quantify topological prediction accuracy (still >38% correct at 50 steps), which is critical for surgical knot tying

## Involves

- Entities: [[TU Darmstadt]] · [[Jan Peters]] · [[Honda Research Institute Europe]]
- Concepts: [[Recurrent State Space Model (RSSM)]] · [[Deformable Linear Objects (DLO)]] · [[Latent Dynamics]] · [[Quaternion Kinematics]] · [[Suturing Autonomy]] · [[Model Predictive Control (MPC)]] · [[World Model]] · [[Deformable Object Dynamics]] · [[Robot Manipulation]] · [[Dreamer]]

## Related sources

- [[G-DOOM - Learning Latent Graph Dynamics]] · [[Real-to-Sim Deformable Object Manipulation]] · [[Notes - Predictive Latent World Models]]

> See the original text for details.
