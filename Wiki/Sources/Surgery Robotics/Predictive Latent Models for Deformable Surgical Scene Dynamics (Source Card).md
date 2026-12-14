---
type: source
domains: [Surgery Robotics]
source_path: "[[Surgery Robotics/13_Predictive Latent World Models/Predictive Latent Models of Deformable Surgical Scene Dynamics]]"
authors: 
venue: 
date: 2026-05-03
tags: [survey, world-model, latent-dynamics, deformable, PLWM]
updated: 2026-08-03
---

## TL;DR

An in-vault research survey on the PLWM subtopic (companion to "Autonomous Surgery Robotics — Literature Review (Organized)"). Its main argument: autonomous soft-tissue surgery is stuck on **forward prediction** - tissue deforms nonlinearly, self-occludes, and changes appearance due to electrocautery/bleeding/irrigation, and analytical FEM/PBD simulators cannot enter the control loop at video frame rate; the common response in 2023→2025 has been to move dynamics learning into **latent space**. The survey splits this line of work into three method families and points out a gap: a combination that no published work has yet addressed.

## Key Contributions / Claims

- **Family A (latent video world models: action-conditioned prediction in pixel/feature space)**: SurgWM (arXiv:2503.02904, MICCAI-w 2025) follows the Genie architecture and is the first surgical world model that can be trained **without action annotations**, inferring latent actions from SurgToolLoc-2022 videos; Cosmos-H-Surgical / "SurgWorld" (arXiv:2512.23162, NVIDIA+JHU) pairs the SATA dataset with an inverse dynamics model that infers pseudo-kinematics, trains a VLA policy on the synthetic action-video pairs, and surpasses the real-data-only baseline; Towards Suturing World Models (arXiv:2503.12531) uses LTX-Video / HunyuanVideo to generate 768×512×49-frame suturing sub-stitch sequences, and the model can distinguish "ideal vs. non-ideal" needle insertions; SurgFUTR (arXiv:2510.12904) performs teacher-student state-change prediction using Sinkhorn-Knopp clustering of state tokens + an ActDyn module, with the accompanying SFPBench benchmark.
- **Family B (RSSM/Dreamer-style latent dynamics for control)**: a smaller latent state + explicit action conditioning, optimized for closed-loop MPC or model-based RL rather than visual fidelity. Includes LR-MPC tissue triangulation (Liu, Colan et al., *Adv. Robotics* 38(5), 2024), G-DOOM (ICRA 2022, keypoint-graph latents + a contrastively trained recurrent GNN, commonly used as a baseline by recent work on surgical deformables), RopeDreamer (RSSM + a quaternion kinematic-chain prior, **40.52% lower** 50-step open-loop error than SOTA on DLOs), and Real-to-Sim (optimizes physics model parameters via residual mapping, bridging learned residuals and classical PBD/FEM cores).
- **Family C (deformable 3D reconstruction with predictive temporal priors)**: SurgicalGaussian, Endo-4DGS, LGS, Free-SurGS, Deform3DGS, SurgicalGS, SurgTPGS (fuses SAM+VLM features into 4D-GS to support text-prompted reasoning). The survey stresses that such work **is not a predictive model in the policy sense**, but instead provides the **scene representation** on which latent dynamics rely for prediction.
- **Gap identified by the survey**: using the 4D-GS field directly as the **observation space** of an RSSM or video diffusion world model - no published work as of the end of 2025. This is the most concrete direction the survey offers for staking a claim.
- **Four open problems**: (1) scarcity of action annotations (online surgical videos generally lack kinematics; SurgWM/SurgWorld are the first credible attempts at latent action inference); (2) absence of force/contact prediction (almost all work predicts pixels or geometry; Berkeley's Force-Aware ACT is one of the few exceptions, and it is not generative); (3) closed-loop deployment vs. offline evaluation (most report only PSNR/FVD; only LR-MPC and the live-animal work of Long et al. 2025 achieve closed-loop control on real hardware); (4) long-horizon consistency (49 frames ≈ 2 s is still SOTA; minute-scale prediction of surgical procedures is unsolved and is the main bottleneck for world-model-driven RL).
- **Resource status**: PDFs of 7 of the 8 cited papers have been added to `13 - Predictive Latent World Models/`; LR-MPC is behind a Taylor & Francis paywall (no arXiv / institutional repository preprint) and must be obtained through a library proxy.

## Involves

- Entities: [[NVIDIA]] · [[Johns Hopkins University]] · [[David Hsu]] · [[dVRK (da Vinci Research Kit)]] · [[da Vinci]] · [[SurgToolLoc Dataset]] · [[SATA Dataset]] · [[SFPBench]] · [[SurgicalGaussian]] · [[G-DOOM]] · [[Genie]] · [[Dreamer]] · [[ManiGaussian]]
- Concepts: [[Latent Dynamics]] · [[World Model]] · [[Recurrent State Space Model (RSSM)]] · [[Latent Video Diffusion]] · [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[Deformable Object Dynamics]] · [[Deformable Object Manipulation]] · [[Deformable Linear Objects (DLO)]] · [[Position-Based Dynamics (PBD)]] · [[4D Gaussian Splatting]] · [[Model Predictive Control (MPC)]] · [[Sinkhorn-Knopp Clustering]] · [[State-Change Learning]] · [[Surgical Anticipation]] · [[Suturing Autonomy]] · [[Force Control]]

## Related sources

- Per-paper deep-reading cards: [[Surgical Vision World Model (SurgWM)]] · [[Cosmos-H-Surgical]] · [[Towards Suturing World Models]] · [[SurgFUTR]] · [[RopeDreamer]] · [[G-DOOM - Learning Latent Graph Dynamics]] · [[Real-to-Sim Deformable Object Manipulation]]
- Same subtopic: [[Notes - Predictive Latent World Models]] · [[Background Roadmap - PLWM Getting-Started Roadmap]]
- Companion document: [[Lit Review - Autonomous Surgery Robotics (Organized)]]

> For details, see the original: `source_path`.
