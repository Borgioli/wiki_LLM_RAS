---
type: source
aliases:
  - Overcoming Imperfect Kinematics in Surgical Robotics Through Sim-to-Real Visuomotor Learning
  - Imperfect Kinematics (ICRA 2026)
  - Overcoming Surgical Robot Kinematic Inaccuracy with Teacher-Student Visuomotor Learning
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_Overcoming Imperfect Kinematics in Surgical Robotics Through Sim-to-Real Visuomotor Learning]]"
authors: Zhaoxuan Yan, Kaizhong Deng, Zhaoyang Jacopo Hu, George P. Mylonas, Daniel S. Elson
venue: ICRA 2026 (arXiv:2606.21396v1)
date: 2026-06-19
tags: [dvrk, kinematic-inaccuracy, teacher-student, dagger, sim-to-real, domain-randomization, keypoints, peg-transfer, low-level-controller]
updated: 2026-10-25
---
## TL;DR

The first real-robot evidence from the [[Hamlyn Centre]] ([[Daniel Elson]]'s group) for a **"no calibration, compensate through visual closed-loop control"** approach to the kinematic inaccuracy of the [[dVRK (da Vinci Research Kit)|dVRK]]. It recasts "kinematic error" as the information gap in a [[Teacher-Student Distillation|teacher-student framework]]: in [[ORBIT-Surgical]] simulation, the teacher receives the **privileged true joint state** and learns trajectory tracking with [[Proximal Policy Optimization (PPO)|PPO]] (0.6 mm); it is then distilled via DAgger into a student (1.2 mm) that receives only **biased proprioception + a preview of the target trajectory + five 2D instrument keypoints**. During training, [[Domain Randomization]] is applied to joint bias (±0.05 rad) and camera pose (±2 cm / ±10°), and the policy is deployed directly [[Sim-to-Real Transfer|sim-to-real]] to real-robot peg transfer. It is positioned as a task-agnostic **low-level trajectory-tracking controller** within a hierarchical policy, not as a task-level policy.

## Key contributions / claims

- **A cheap and convincing diagnostic experiment**: a demonstration trajectory is translated along x, and open-loop [[Inverse Kinematics|IK]] replay succeeds 20/20 at 0 / ±2 cm but 0/20 from ±4 cm onward. Success at the original position is an illusion, since the configuration-dependent error at that location is "baked into" the trajectory. The proposed method maintains 11–19/20 (55%–95%) from −4 to +6 cm. This pins the dVRK error down as a **configuration-dependent deterministic bias**, consistent with the attribution in Caveats on the First-Generation dVRK.
- **The teacher must first be fine-tuned into a "recovery expert"** (Stage 2 injects progressively increasing joint perturbations); otherwise the expert labels DAgger queries in off-course states are unreliable. This step also costs no accuracy (0.6 mm in both Stage 1 and Stage 2). It is a way of **manufacturing** DAgger's premise that "the expert is trustworthy everywhere."
- **A multiplicatively coupled position-orientation reward** ($\exp(-e_{pos}/\sigma^2_{pos} - e_{orn}/\sigma^2_{orn})$, weight 8, far larger than the sum of the other four terms) forces the policy to reduce both types of error simultaneously; it is paired with an 8-level curriculum that tightens the position threshold from 0.3 m to 1 mm.
- **The visual state is effective but has no redundancy**: 5 px Gaussian noise costs only 10 percentage points (9→8/10), occluding 2 points drops it to 3/10, and occluding 4 points, or providing no keypoints at all during training, gives 0/10. The policy is therefore not getting by on guesswork from biased proprioception.
- **Camera pose randomization buys viewpoint robustness**: with the camera offset by ±3 cm / ±10°, it achieves 13/20 and 8/20, vs. 7/20 and 3/20 for [[ACT (Action Chunking with Transformers)|ACT]]. ⚠️ The comparison is not fully like-for-like: ACT is a task-level policy learned from 80 demonstrations with full images as input; the proposed method is a tracking controller that is given the target trajectory and takes keypoints as input.
- **Self-reported limitations**: keypoints require manual initialization (tracked with pyramidal LK optical flow) and are sensitive to occlusion and lighting; the simulation injects only **linear** (constant) joint bias, and the nonlinear error of the dVRK is not modeled; only one task, peg transfer, was evaluated.

## Related topics

- Entities: [[Daniel Elson]] · [[Hamlyn Centre]] · [[Imperial College London]] · [[dVRK (da Vinci Research Kit)]] · [[ORBIT-Surgical]] · [[Isaac Sim]] · [[ACT (Action Chunking with Transformers)]] · [[SRT-H]]
- Concepts: [[Kinematic Calibration]] · [[Teacher-Student Distillation]] · [[Privileged Learning]] · [[Imitation Learning]] · [[Behavior Cloning]] · [[Domain Randomization]] · [[Sim-to-Real Transfer]] · [[Proximal Policy Optimization (PPO)]] · [[Inverse Kinematics]] · [[Reinforcement Learning]] · [[Relative Action Formulation]]

## Related sources

- [[DAgger - Imitation Learning via Dataset Aggregation]]: the core algorithm for student distillation; this paper's Stage 2 teacher fine-tuning and dual-buffer sampling both serve to make its premise hold
- [[ACT - Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware]]: the inspiration for the student architecture, and also the baseline for the viewpoint robustness experiments
- [[Surgical Robot Transformer (SRT)]] / [[SRT-H]]: references [15]/[13] of this paper, high-level task policies that sit on top of it; the relative action formulation of SRT is another way around the same kinematics problem
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]]: a **simulation-only** counterpart within the same framework (SurRoL, SAC teacher + teacher-driven offline distillation): that paper studies "how to choose the distillation loss," while this paper studies "how to collect the data" (DAgger + recovery expert) and real-robot deployment

> For details, see the original text: `source_path`. Local PDF [[Overcoming Imperfect Kinematics in Surgical Robotics Through Sim-to-Real Visuomotor Learning.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
