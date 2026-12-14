---
type: concept
aliases:
  - IDM
  - Inverse Dynamics Model
  - Inverse Dynamics Model (IDM)
domains:
  - Surgery Robotics
tags: []
updated: 2026-11-30
sources: 17
---

**Inverse Dynamics Model (IDM)** is a class of neural network models that predicts, in reverse, the action a_t that produced a state transition (s_t, s_{t+1}). It runs in the opposite direction to a forward dynamics model (which predicts s' given s, a): an IDM uses the difference between two observed frames to infer pseudo-action labels, with no need for real action recordings.

## Why It Matters

One of the core reasons surgical video data is scarce is that **action labels are extremely hard to obtain**: most historical surgical videos contain only endoscopic images, with no corresponding robot kinematics or joint angle records. IDM offers a data flywheel path around this bottleneck:
1. Collect large volumes of unlabeled surgical video;
2. Use an IDM to infer pseudo-action labels from adjacent frames;
3. Train a [[World Model]] or an [[Imitation Learning]] policy on (video frame, pseudo-action) pairs.

Both [[SurgWM (Surgical Vision World Model)]] and [[Cosmos-H-Surgical]] take this path, turning massive amounts of unlabeled laparoscopic video into usable training data.

## Prerequisites

[[World Model]] (forward `s,a→s'`) · [[Imitation Learning]] → (IDM, inverse `s,s'→a`)

—— To understand IDM, you first need a forward dynamics model as a point of comparison (IDM reverses its direction), and IL's goal of "learning actions from data" — IDM is precisely the tool that fills in pseudo-labels for data lacking action annotations and feeds them to IL / World Models.

## Variants / Lineage

- **Lightweight frame-difference-based IDM**: uses adjacent-frame pixel differences or optical flow directly as pseudo-actions, with no explicit IDM network needed, but with limited accuracy.
- **Learned IDM**: trains a standalone neural network (CNN / Transformer) to predict the action vector from (frame_t, frame_{t+1}), which is more accurate.
- **Joint training of IDM + [[World Model]]**: the IDM and the forward predictor share representations and supervise each other within the same framework (as in some of the ideas in [[V-JEPA 2]]).
- **Contrastive IDM**: trained within a contrastive learning framework, with the IDM loss serving as an auxiliary objective to improve representation quality.

## vs.

- **vs. forward dynamics model**: a forward model predicts s' = f(s, a) and needs the action as input; an IDM infers a = g(s, s') in reverse and needs no action as input, making it suitable for video data without action annotations.
- **vs. [[World Model]]**: a World Model does forward prediction, while an IDM is a backward labeling tool; an IDM usually serves as a data preprocessing component for a World Model, not a replacement for it.
- **vs. [[Inverse Kinematics]] (IK)**: IK is a geometric/analytical method, while IDM is a learned method; IDM is suited to end-to-end labeling in visual observation space, and IK to joint-space solving with a known robot model.

## Related

- [[World Model]]
- [[World Action Model (WAM)]]
- [[SurgWM (Surgical Vision World Model)]]
- [[Cosmos-H-Surgical]]
- [[Imitation Learning]]
- [[V-JEPA 2]]
- [[Deformable Object Dynamics]]
- [[Surgical Phase Recognition]]
- [[Levels of Autonomy (LASR)]]
- [[Human Data]]
- [[DreamDojo]]
- [[Egocentric Video]]
- [[Executability Gap]]
- [[Motion Retargeting]]

## Appears in

- [[Genie - Generative Interactive Environments]] (LAM is essentially an unsupervised IDM: it looks at two consecutive frames and works backward to the discrete inter-frame action)
- [[DreamGen - Video World Models for Robot Learning]] (the default route for back-labeling dream videos with pseudo-actions)
- [[Cosmos-H-Surgical]]
- [[Notes - Predictive Latent World Models]]
- [[World Action Models - A Survey]] (solving for actions from the generated future in a predict-then-act cascade is an IDM usage)
- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (back-labels synthetic neural trajectory videos with pseudo-actions, DiT+flow matching)
- [[PLDM (Planning with a Latent Dynamics Model)]] —— ⭐ **The set of empirical evidence most worth recording on this page**: PLDM uses IDM as one component of its anti-collapse objective ($\omega\mathcal L_{\text{IDM}}$, regressing the action from two adjacent latents). Term-by-term ablation shows that its effect is **conditional**: ==removing IDM causes **no change at all** in success rate (98.0 → 98.0) on Two-Rooms with a **single fixed layout**, but a **drop of 23 points (98.7 → 75.5)** on Diverse Maze with **multiple layouts**== ⟹ **IDM is useful only when "the background changes from episode to episode"**. This matches exactly the conditional structure of Proposition 3 in Appendix L of [[H-JEPA (Hierarchical JEPA)]] (IDM is the only $\Omega(1)$ barrier) + the corollary of Proposition 1 (marginal regularization suffices when the background is fixed) —— ==yet neither paper spells out this correspondence==. Another related piece of evidence is in Table 6 of the same paper: **TD-MPC2 collapses to 0.0% once reward prediction is removed, and returns to 35.0% when IDM is added**.
- [[VPP2]] — the action expert is explicitly described as learning an **implicit** IDM (conditioned on the predicted future, rather than explicitly solving for the action)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] (criticizes the IDM pseudo-kinematics of Cosmos-H-Surgical for still requiring kinematic labels and being limited by robot configuration, and switches to purely latent actions)
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — IDM pseudo-kinematics are "imperfect but informative" and are used for VLA training

## Next

- [[Action-Free Training]] —— IDM is its key enabler: once pseudo-actions are inferred from pure video (with no action records), policies / world models can be trained on action-free data, bypassing the action labeling bottleneck.
