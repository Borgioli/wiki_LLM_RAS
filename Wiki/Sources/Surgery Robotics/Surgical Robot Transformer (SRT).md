---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Surgical Robot Transformer (SRT) - Imitation Learning for Surgical Tasks]]"
url: https://arxiv.org/abs/2407.12998
authors: Ji Woong Kim, Tony Z. Zhao, Samuel Schmidgall, Anton Deguet, Marin Kobilarov, Chelsea Finn, Axel Krieger
venue: CoRL 2024 (Oral) (per the project page); arXiv 2407.12998v1 (8 pages of main text + appendix, 15 pages in total)
date: 2024-07-17
tags: [imitation-learning, dVRK, relative-action, ACT, JHU, surgical-autonomy, wrist-camera]
updated: 2026-11-08
aliases: [SRT, Surgical Robot Transformer]
---

> In-depth notes: [[Notes_Surgical Robot Transformer (SRT) - Imitation Learning for Surgical Tasks]] (this card was rewritten after a full read-through on 2026-11-08) · PDF: [[Surgical Robot Transformer (SRT) - Imitation Learning for Surgical Tasks.pdf]]

## TL;DR

The predecessor of [[SRT-H]], answering the question "can imitation learning be done directly on the da Vinci?". The set-up joints of the [[dVRK (da Vinci Research Kit)|dVRK]] measure angles with potentiometers only, and the [[Forward Kinematics|forward kinematics]] error can reach 5 cm (citing Caveats on the First-Generation dVRK). Training [[ACT (Action Chunking with Transformers)|ACT]] with **absolute** end-effector poses as actions gave **0 successes** on all three tasks. After switching to **relative actions**, the policy looks only at 4 image streams (stereo endoscope + two wrist cameras) and takes no kinematics as input. It reached 10/10, 9/9 and 18/20 on the three tasks of tissue lifting, needle pickup and handover, and knot tying, respectively, without any kinematic correction.

## Key contributions / claims

- **Relative motion is more consistent than absolute kinematics**: when replaying an "∞"-shaped trajectory after moving the SUJ, the RMSE of the absolute representation rose from 0.6 mm to 1.9 / 2.8 mm; both relative representations stayed stable at 0.7–0.9 mm across all three setup configurations.
- **Three action representations**: camera-centric (absolute pose in the endoscope frame, equivalent to the approach of [[Position-Based Visual Servoing (PBVS)|PBVS]]) → tool-centric (all deltas defined in the current end-effector frame; the subtraction cancels the kinematic terms of the endoscope arm) → **hybrid-relative** (translation deltas defined in the fixed endoscope-tip frame, rotation deltas defined in the current end-effector frame). Hybrid fixed the handover phase with large rotations (5/9 → 9/9) and was on par with tool-centric on the other tasks. (Added in the notes) The cost is that the translation deltas of hybrid are expressed in the endoscope frame, so the rotational error of the endoscope arm kinematics is no longer cancelled; only the constant translational offset is cancelled.
  - This is the written origin of the definition: the HF model card of [[Open-H-Embodiment]] cites this paper directly when defining the "hybrid relative action" for [[Versius]]; the relative Cartesian actions of [[Cosmos-Surg-dVRK]] also share the same origin.
- **Wrist cameras are critical**: without them, overall knot tying dropped from 18/20 to 4/20, which the authors attribute to depth information. The clinical da Vinci has no wrist cameras, which is in tension with the inference that "clinical data can be used directly" (pointed out by the author of the notes).
- Under comparable settings, ACT (chunk 100) was clearly stronger than [[Diffusion Policy]] (chunk 32; overall knot tying 18/20 vs 4/20), but the hyperparameters of the two were not aligned.
- Regarding the alternative route of [[Hand-Eye Calibration]], the authors argue that calibration requires ground truth at both the data-collection and inference ends, and is not applicable to clinical data that has already been collected.

## Related entities and concepts

- Entities: [[Johns Hopkins University]] · [[Axel Krieger]] · [[Chelsea Finn]] · [[Tony Zhao]] · [[dVRK (da Vinci Research Kit)]] · [[SRT-H]] · [[ACT (Action Chunking with Transformers)]]
- Concepts: [[Imitation Learning]] · [[Behavior Cloning]] · [[Action Chunking]] · [[Diffusion Policy]] · [[Relative Action Formulation]] · [[Forward Kinematics]] · [[Hand-Eye Calibration]] · [[Position-Based Visual Servoing (PBVS)]] · [[Camera-Frame Action Representation]]

## Related sources

- [[SRT-H]]: the direct follow-up, which adds language conditioning and a hierarchical framework and completes ex vivo porcine gallbladder removal ([[Cholecystectomy]]).
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]]: a follow-up from the same group that replaces the kinematics with estimates from monocular video; success rates drop to 70–75 % of those of the ground-truth version.
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]]: the same kinematics problem, tackled via sim-to-real visuomotor learning.
- [[ACT-ALOHA - Action Chunking with Transformers]] · [[Diffusion Policy - Visuomotor Policy via Action Diffusion]]: the two policy architectures used in this paper.
- [[Cosmos-Surg-dVRK]] · [[Lit Review - Autonomous Surgery Robotics (Organized)]]
