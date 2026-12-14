---
type: source
aliases:
  - Real-time Capable Learning-based Visual Tool Pose Correction via Differentiable Simulation
  - Visual Tool Pose Correction (arXiv 2025)
  - Yang & Chua 2025
  - Instrument Pose Correction Trained with Differentiable Simulation
domains: [Surgery Robotics]
source_path: "[[Notes_Real-time Capable Learning-based Visual Tool Pose Correction via Differentiable Simulation]]"
authors: Shuyuan Yang, Zonghe Chua
venue: arXiv:2505.08875v2 preprint (Case Western Reserve University; v2 2026-03-16 calls itself a letter, no journal stated)
date: 2025-05-13
tags: [dvrk, pose-estimation, differentiable-rendering, vision-transformer, hand-eye-calibration, real-time, markerless, optical-tracking]
updated: 2026-10-28
---
## TL;DR

Yang & Chua at Case Western built a **differentiable dVRK kinematics + [[Differentiable Rendering|rendering]] simulator** written in PyTorch (same API and CAD as [[SurRoL]]) and used it to train a [[Vision Transformer (ViT)|ViT]]: the inputs are the instrument mask ([[Segment Anything (SAM)|SAM 2.1]]), keypoints (DeepLabCut) and shaft edge lines from the real endoscope image, plus the same kinds of features "rendered from the encoder readings"; **a single forward pass** outputs a 10-dimensional correction (a lumped 6D transform from the camera to the PSM outer roll + 4 visible joint angles). The training signal comes from re-rendering the corrected pose and comparing it with the image, so **no pose labels are needed**; the network is first pretrained on synthetic data using the injection model of [[Improving the Realism of Robotic Surgery Simulation via Error Injection|Barragan 2024]] and then fine-tuned on real data (validation loss about 15% better). It runs at **21.45 Hz** in stereo, 4–8 times faster than the iterative gradient descent baseline, with comparable accuracy.

## Key contributions / claims

- **Translation is half corrected, orientation is barely correctable**: the translation "norm" in Table I is 6.33 mm (−50.75%); however, this "norm" is approximately equal to the Z axis and appears to be a "difference of norms" rather than a 3D error —— combining the individual axes gives ≥ 6.85 mm (estimate by the note author). The per-axis rotation RMSE is still 9–16°, and the "norm" of 16° is likewise not a geodesic angular error. Monocular vision cannot resolve depth.
- ⭐ **A template for collecting continuous-motion ground truth**: one person alternately teleoperates the ECM and the PSM, while a MicronTracker optically tracks the ECM tip and the two jaws, with Kalman smoothing at **50 Hz**; 100 trajectories of about 1 minute each × 5 scenarios (including shaft deflection under load and occlusion). This is the **only** dataset this vault has read so far that measures dVRK end-effector pose **without stopping**.
- **The ground truth itself is biased**: the x-axis error increases for all methods, which the authors partly attribute to a systematic ground-truth bias introduced by the hand-eye calibration performed before data collection (not quantified), and they consider 1 mm-level differences to be below the ground-truth noise —— "obtaining accurate end-effector pose labels for the dVRK is itself difficult".
- **Counterintuitive ablation**: without keypoints, training fails early (the end effector runs out of the field of view); **removing the shaft edge lines actually gives the best result** (3.16 mm), and removing the mask is also better —— the authors speculate that the redundant features have gradients pointing in opposite directions.
- **Observation**: gravity × transmission backlash makes the joint error grow when the **ECM** is close to vertical (corroborating evidence that [[Hysteresis|hysteresis]] varies with configuration and load); the error distribution resembles a mixture of multiple Gaussians, so a one-time calibration may drift.
- ⚠️ **The joint correction is not validated separately**, and the q4 (outer roll) correction is structurally equivalent to "rotating the lumped transform about the shaft axis", with the two separated only implicitly by the tanh limits —— the q4 correction has no interpretable physical meaning (inference by the note author); the promised open-source differentiable simulator comes with no link.

## Related entities and concepts

- Entities: [[dVRK (da Vinci Research Kit)]] · [[SurRoL]] · [[Segment Anything (SAM)]]
- Concepts: [[Differentiable Rendering]] · [[Vision Transformer (ViT)]] · [[Hand-Eye Calibration]] · [[6-DoF Pose Estimation]] · [[Sim-to-Real Transfer]] · [[Hysteresis]] · [[Kalman Filter]]

## Related sources

- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — the direct comparison target ([20] in this paper): a per-frame iterative version of the same problem; this paper argues that its one-time calibration will drift
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — provides the noise injection model used for synthetic pretraining
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] — the magnitude of wrist error (0.15–0.26 rad ≈ 2–4 mm at the tip) is the yardstick for "ground truth must be at least an order of magnitude better"
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] — [14] in this paper, representative of the marker / RGBD physical apparatus approach

> For details see the original: `source_path`. Local PDF [[Real-time Capable Learning-based Visual Tool Pose Correction via Differentiable Simulation.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
