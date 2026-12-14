---
type: source
aliases:
  - "SurgiPose: Estimating Surgical Tool Kinematics from Monocular Video for Surgical Robot Learning"
  - SurgiPose
  - Chen 2025 SurgiPose
  - Instrument Kinematics Estimation from Monocular Video
domains: [Surgery Robotics]
source_path: "[[Notes_SurgiPose - Estimating Surgical Tool Kinematics from Monocular Video for Surgical Robot Learning]]"
authors: Juo-Tung Chen, XinHao Chen, Ji Woong Kim, Paul Maria Scheikl, Richard Jaepyeong Cha, Axel Krieger
venue: IROS 2025, pp. 20912–20919 (arXiv:2512.18068v1, journal_ref)
date: 2025-12-19
tags: [dvrk, pose-estimation, differentiable-rendering, gaussian-splatting, imitation-learning, learning-from-video, krieger-lab]
updated: 2026-10-30
---
## TL;DR

The [[Axel Krieger]] group wants to supply the missing **action labels** for [[Surgical Robot Transformer (SRT)|SRT]]-style surgical [[Imitation Learning|imitation learning]]: surgical videos online offer only monocular footage with no kinematics, and SurgiPose attempts to recover the kinematics from the video. Method: [[Segment Anything (SAM)|SAM2]] segments the instrument → a 3×3 grid × 36 in-plane rotations gives 324 candidates for coarse estimation → refinement by [[Differentiable Rendering|differentiable rendering]] with a joint-angle-conditioned Gaussian splatting instrument model trained following Differentiable Robot Rendering (Liu et al., CoRL 2024) (loss $0.8(1-\text{SSIM}) + 0.2\,\text{MSE}$), optimizing the 6-DoF pose plus 3 joint angles (wrist pitch and the two gripper jaws), followed by frame-to-frame tracking in which each frame hands off to the next. **No robot kinematics are used at all.**

## Key contributions / claims

- **Multi-hypothesis initialization**: the authors argue that with differentiable rendering alone, a poor initial value leads into local minima, so they enumerate grid positions + in-plane rotations and pick the best initial value by per-pixel average loss. ⚠️ However, there is **no quantitative ablation of the coarse estimation**.
- **Trajectory error** ([[dVRK (da Vinci Research Kit)|dVRK Si]], fixed ECM): ADE of 9.7 mm (tissue lifting) and 12.0 mm (needle pickup); there is a systematic positive bias in the depth direction (mean +6.6 / +5.6 mm, which the paper describes as biased far), and the authors speculate that rendering may favor "smaller and farther". ⚠️ The paper says z is the axis with the largest error in both tasks, but on needle pickup the x mean error of −6.84 mm is larger (note author checked Table I).
- **Downstream policy** ([[ACT (Action Chunking with Transformers)|ACT]] + SRT hybrid-relative actions + wrist cameras, 220 / 224 demonstrations): the policy trained on estimated kinematics succeeded 7/10 and 6/10, versus 10/10 and 8/10 when trained on ground truth. The authors call this "comparable", but it is really a feasibility demonstration. The note author infers that the relative action representation can cancel a constant bias, which may be why the estimated kinematics are still usable.
- ⚠️ **Only end-effector position was evaluated**: there is no rotation error or joint-angle error; SurgRIPE and ex vivo cholecystectomy (ProGrasp) have only qualitative figures. In addition, the update rules have several notational problems: the sign of $\delta=-0.02$, the reuse of $\alpha$, and $R(I+\alpha\nabla R)$ not lying on $SO(3)$.

## Related entries

- Entities: [[Axel Krieger]] · [[dVRK (da Vinci Research Kit)]] · [[Segment Anything (SAM)]] · [[ACT (Action Chunking with Transformers)]] · [[SRT-H]]
- Concepts: [[Differentiable Rendering]] · [[6-DoF Pose Estimation]] · [[Imitation Learning]] · [[Action Chunking]] · [[Forward Kinematics]] · [[Relative Action Formulation]]

## Related sources

- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]]: a comparison work also from IROS 2025 (Liang), with single-frame calibration, use of encoder readings, silhouette rendering, and 500 candidate initial values; SurgiPose, in contrast, does video tracking, uses no kinematics, and renders RGB appearance
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]]: a real-time, single-forward-pass approach, with external optical ground truth
- [[Surgical Robot Transformer (SRT)]]: source of the full recipe for the downstream policy (ref. [34] of this paper)

> For details see the original: `source_path`. Local PDF [[SurgiPose - Estimating Surgical Tool Kinematics from Monocular Video for Surgical Robot Learning.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
