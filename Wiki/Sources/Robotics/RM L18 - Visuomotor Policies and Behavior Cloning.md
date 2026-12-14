---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_18_visuomotor_bc_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
A shift from classical manipulation control to end-to-end pixels-to-torques visuomotor policies. Core argument: once the state of objects in the environment is included in the full state, the control input matrix $\mathbf{B}$ becomes low-rank and the system is **underactuated**, so the two-stage paradigm of "estimate the world first, then control" fails on tasks such as chopping onions or tying shoelaces. The way out is to imitate human demonstrations: behavior cloning, with Diffusion Policy/ACT used to handle the challenge of multimodality.

## Key Contributions / Claims
- **Environment degrees of freedom → underactuation**: under the full state $\mathbf{q}_{full}=[\mathbf{q}_{robot};\mathbf{q}_{obj}]$, no actuator acts directly on the objects, $\text{rank}(\mathbf{B})<\dim(\mathbf{q})$, and manipulation is in essence a long-horizon optimal control/RL problem.
- **Control → supervised learning**: demonstrations are collected by teleoperation, turning the problem into sequence learning $\pi_\theta:\{o_t,\dots\}\to\{a_t,\dots\}$; behavior cloning directly maximizes the log-likelihood, and 50–200 demonstrations are enough.
- **Pixels-to-torques end-to-end**: a perception backbone (ResNet/ViT) + a small control head; intermediate representations need not be interpretable, which reduces the design burden.
- **The challenge of multimodal demonstrations**: humans go around an object either to the left or to the right, and MSE regression learns an invalid "average"; the conditional distribution $p(a\mid o)$ must be learned. Diffusion Policy models it elegantly with a denoising process, while ACT uses a CVAE + action chunking.
- **Predicting action sequences** rather than single steps: this reconciles closed-loop stability with multimodality (stable within a path, multimodal across paths).
- The large-scale route of RT-1/RT-2 emphasizes cross-task generalization and VLA; Diffusion Policy emphasizes single-task dexterity.

## Involves
- Entities: [[Russ Tedrake]] · [[Toyota Research Institute]] · [[ACT (Action Chunking with Transformers)]] · [[Shuran Song]]
- Concepts: [[Behavior Cloning]] · [[Imitation Learning]] · [[Diffusion Policy]] · [[Teleoperation]] · [[Underactuation]] · [[Action Chunking]] · [[Vision-Language-Action Model (VLA)]] · [[Denoising Diffusion Probabilistic Models (DDPM)]]

## Related sources
- Previous lecture: [[RM L17 - Deep Perception and Pose Estimation]] · Next lecture: [[RM L19 - Reinforcement Learning and MDPs]]
- Control foundations: [[RM L14 - Force Control]] · [[RM L15 - Arm Control and Inverse Dynamics]]
- Cross-course: [[UR L24 - Imitation Learning Wrap-Up]] (a survey of imitation learning from the underactuation perspective)

> For details, see the original: `source_path`.
