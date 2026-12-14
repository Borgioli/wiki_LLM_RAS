---
type: concept
aliases: [Motion Retargeting, Retargeting]
domains: [Robotics]
tags: [concept, human-data, cross-embodiment, dexterous-manipulation, humanoid]
updated: 2026-10-26
sources: 4
---
**Motion Retargeting** refers to mapping motion recorded on a **source embodiment** (human hand keypoints, human MoCap / SMPL trajectories) into trajectories that a **target embodiment** (multi-fingered dexterous hand, humanoid robot) can execute under its own kinematic constraints. It is a coordinate transformation at the geometric/kinematic level, not policy learning.

## Why It Matters

- It is the **mandatory gate** on the route of "humans are the most scalable data source": [[Egocentric Video]] and MoCap themselves contain no robot action labels, and retargeting is the step that turns them into a supervision signal. In [[Survey of NVIDIA Papers]], ASAP, HOVER, SONIC, CHIP, EgoScale, DexUMI, DreamGen and DreamDojo all use AMASS / Ego4D / TRAM-SMPL or self-collected first-person data as their core supervision source, and all of them presuppose retargeting.
- **What happens without it**: human data can only be downgraded to a pretraining corpus for **representation learning** (it can be understood but not acted out), and all action supervision has to fall back to [[Teleoperation]] — that is, the cost structure of [[DROID]], where 18 institutions spent 12 months to obtain 76k trajectories, and the teleoperation burden in bimanual multi-fingered settings is a notch higher still.
- **It is also a source of error**: VideoManip's explicit 3D reconstruction route (MoGe-2 + HaMeR + FoundationPose + ContactOpt) outperforms the retargeting baseline by **15.87%** across 7 real-robot tasks; DexUMI found empirically that **reading exoskeleton encoder joint angles directly is more accurate than visual retargeting**, and that relative fingertip trajectories are more robust than absolute positions. In other words, how well this step is done directly determines the signal-to-noise ratio of human data.

## Variants / Lineage

- **IK-style keypoint alignment**: VideoManip and UniDex use IK-based fingertip alignment; UniDex goes further with PyBullet multi-end-effector IK + 6-DoF base offset sliders for **human-in-the-loop** manual fine-tuning.
- **Constrained optimization**: EgoScale maps 21 MANO keypoints to the 22-DoF Sharpa hand.
- **Hardware co-design**: DexUMI uses bilevel optimization to jointly tune joint positions and link lengths, aligning the fingertip workspaces of the exoskeleton and the robot hand — moving retargeting forward into the mechanical design stage.
- **Three ways to bypass retargeting**: ① read the encoders directly (DexUMI); ② replace per-hand mapping with a functionally aligned shared action space (UniDex's **FAAS**, 82-dimensional, where functionally similar actuators map to shared indices); ③ change the level of alignment — LaST-HD argues that geometric/kinematic retargeting is not enough and instead aligns at the level of **physical dynamics consequences** (using the latent features of an action-conditioned world model as domain-invariant supervision).

## vs.

- **vs. [[Cross-Embodiment Generalization]]**: retargeting is a one-off rewrite on the **data side** (offline conversion of source trajectories into ones executable by the target embodiment), whereas cross-embodiment is a generalization goal on the **policy side**. Retargeting only addresses the kinematic gap, not the dynamics gap — which is why ASAP additionally stacks a residual delta-action model (see [[Residual Reinforcement Learning]]) on top to close the sim-to-real dynamics gap.
- **vs. [[Inverse Dynamics Model (IDM)]] / [[Latent Action Model]]**: all three supply actions for action-free video. Retargeting takes the **explicit geometry** route (hand/body pose must be reconstructed first, and errors accumulate along the cascade); IDM / latent action take the **learned inference** route (no pose estimation needed, but the physical consistency of pseudo-labels and generated video is not guaranteed, which may inject "hallucinated physics" into downstream policies).
- **vs. [[Teleoperation]]**: teleoperation is essentially **online, real-time** retargeting (VR controller → end-effector pose), with a human correcting errors in the loop; this entry usually refers to **offline batch processing** of already recorded human data, with no correction loop.

## Related

- [[Egocentric Video]] · [[Human Data]] · [[Teleoperation]] · [[Dexterous Manipulation]]
- [[Embodiment Gap]] · [[Cross-Embodiment Generalization]] · [[Humanoid Robotics]] · [[Whole-Body Control (WBC)]]
- [[Inverse Dynamics Model (IDM)]] · [[Latent Action Model]] · [[Behavior Foundation Model (BFM)]] · [[Sim-to-Real Transfer]]

## Appears in

- [[Survey of Human Data Transfer in Dexterous Manipulation]] —— the common technology stack of five papers, giving each paper's retargeting approach one by one
- [[Survey of NVIDIA Papers]] —— "Motion retargeting + MoCap/human video" is listed as one of the seven shared technology stacks of this line of work
- [[LaST-HD - Latent Physical Reasoning from Human Data]] —— explicitly argues that retargeting alone is not enough
- [[SuperMimic]] —— downstream: the retargeted reference motions are turned into physically executable motions by a single-GPU tracker
