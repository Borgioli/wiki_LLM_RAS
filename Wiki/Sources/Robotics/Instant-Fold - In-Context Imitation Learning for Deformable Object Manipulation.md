---
type: source
aliases:
  - Instant-Fold
  - Instant-Fold Source Card
domains: [Robotics]
source_path: "[[Notes_Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]]"
authors: Yilong Wang, Cheng Qian, Edward Johns (Imperial College London, The Robot Learning Lab)
venue: CoRL 2026 (arXiv 2606.04269v2)
date: 2026-06-02
tags: [deformable-object-manipulation, cloth-folding, in-context-imitation-learning, flow-matching, contrastive-learning, sim-to-real, bimanual]
updated: 2026-11-02
---

## TL;DR

There is no single right answer to folding clothes: whether to fold the sleeves or the body first, or whether to lead with the left hand or use both hands simultaneously. These "manipulation modes" differ even in their intermediate deformation sequences and are hard to describe clearly in language. Instant-Fold takes the in-context imitation learning (ICIL, the [[Imitation Learning]] version of [[In-Context Learning]]) of Edward Johns' group from rigid bodies to [[Deformable Object Manipulation|deformable objects]] for the first time: **given 3–4 keyframes from a human demonstration, it directly executes the same way of folding at test time, with no gradient updates**. It has two stages, both trained entirely in FleX simulation: ① **temporal [[Contrastive Learning|contrastive]] pretraining** with dense correspondence supervision from simulation particle identities (DINOv3 + [[LoRA]]), yielding 3D geo-semantic cloth tokens that are temporally consistent under deformation; ② a spatial-then-temporal context encoder + a rectified-flow action decoder (built on 3D FlowMatch Actor) that outputs bimanual Cartesian trajectories. On 60 unseen garments, C-SR@95 for held-out folding modes is **58.3%** (best language-conditioned baseline 28.7%, ICRT 21.3%); zero-shot on the real robot, the Fold 1 average is **60.9% vs 29.7% for the strongest baseline**.

## Key contributions / claims

- **Demonstrations are a better task interface than language, and the gap lies in "how to do it" rather than "which one to do"**: without pretraining, the two select the correct folding mode with similar accuracy (75.0 vs 73.5), but execution success rate differs by a factor of two (20.2 vs 42.3). The language baseline is essentially "3DFA + the cloth tokens of this paper", so it counts as a controlled comparison.
- **Simulation particle identity = free dense correspondence supervision**: soft-weighted SupCon, with only forward (source→target) contrast, because self-occlusion during folding causes many-to-one mappings. Without this step, the features of a frozen DINOv3 drift under large deformation (tracking error 21.2 → 5.51 cm), and held-out C-SR@95 goes 58.3 → 42.3.
- **The two most critical components for long-horizon bimanual folding are complementary**: the keypose auxiliary branch (explicitly predicts the next grasp/release pose at every step; removing it gives −39.4%) and the context encoder (−37.1%); removing both gives −50.9%. The sparse grasp/release timing has to go through a separate state-event pathway, otherwise "fold simultaneously" collapses into "fold sequentially".
- **Context diversity scaling**: training folding modes 4 → 8 → 16, held-out 38.7 → 58.3 → 63.7. This is a small-scale ICL signal, but the 16 modes are hand-designed.
- **Zero-shot cross-embodiment**: both states and actions are expressed in the camera frame and the robot arms are not part of the visual input ([[Camera-Frame Action Representation]]), so the same method runs on dual Franka arms in Isaac Lab and on a real Dobot. Demonstrations come directly from human hands: grasp and release points are recovered by hand tracking, with no teleoperation needed ([[Human Data]]).
- **The [[Sim-to-Real Transfer]] recipe is narrow**: cloth physics parameters are **not randomized** (for simulation stability). The real robot relies on real-time SAM2 segmentation + gripper occlusion templates added during training + 30% perturbed gripper states to generate recovery trajectories. Among the real-robot failure modes, "edges not drooping" and "stiff fabric" correspond exactly to the absence of material randomization.
- ⚠️ **Limitations**: the end-effector orientation is fixed, with only xyz translation + open/close; training trajectories are scripted pick-and-place. Single seed, and confidence intervals are across garments rather than across seeds. Quantitative real-robot results cover only Fold 1, and initial states do not start from a crumpled ball. **Internal contradiction in the paper**: the per-context "C-SR@95" in appendix Fig. 10 (≥88.3) is incompatible with the 58.3 in Table 1; the notes infer that what it actually plots is Ctx. Acc.

## Involves

- Entities: [[Imperial College London]] · [[Segment Anything (SAM)]] (SAM2 real-time cloth segmentation) · [[Isaac Sim]] (Isaac Lab sim-to-sim) · [[Franka Panda]]
- Concepts: [[Imitation Learning]] · [[In-Context Learning]] · [[In-Context Policy Adaptation]] · [[Deformable Object Manipulation]] · [[Contrastive Learning]] · [[Flow Matching]] · [[Action Chunking]] · [[Position-Based Dynamics (PBD)]] (FleX particle simulation) · [[Sim-to-Real Transfer]] · [[Camera-Frame Action Representation]] · [[Cross-Embodiment Generalization]] · [[Human Data]] · [[LoRA]]

## Related sources

- [[G-DOOM - Learning Latent Graph Dynamics]] — the keypoint representation route mentioned in §2 of this paper (cited as [10]); also cloth manipulation with FleX training + zero-shot deployment on a real robot. It uses sparse keypoints + graph dynamics + MPC, whereas this paper uses 64 geo-semantic tokens + a demonstration-conditioned closed-loop policy
- [[Flow Matching for Generative Modeling]] — the rectified-flow objective of the action decoder in Eq. 3
- [[Qwen-RobotManip (paper)]] — likewise uses camera-frame actions for cross-embodiment alignment and likewise takes the "in-context" route, but its context is the execution history of the current episode (to adapt to the embodiment), while the context in this paper is a separate demonstration (to specify how the task is done)
- [[SimRetract - Zero-Shot Sim-to-Real Retractor Take-Over]] — another route that is purely simulation-based with zero real-robot demonstrations, likewise crossing the sim-to-real gap by using segmentation masks to remove the environment from the input
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — this paper slices demonstration keyframes at gripper open/close events; surgical data with pedal / gripper signals could be sliced into subtask keyframes by the same rule (a transfer idea of the note author)

> For details see the original text: `source_path` (includes section-by-section PDF page anchors, Eq. 1–3, raw values from Table 1–10, and per-item real-robot success rates and failure modes). This card only synthesizes and cross-references; it does not reproduce the full text.
