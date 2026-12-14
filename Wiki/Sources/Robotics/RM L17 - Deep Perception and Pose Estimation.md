---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_17_deep_perception2_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
The second lecture on deep perception, whose core question is "as a roboticist, what intermediate representation should you ask the perception network to output?" Tedrake's position: **pose is both too specific and too hard**, and lightweight task-oriented representations (keypoints, dense correspondences, grasp scores) are often more practical. It traces a design spectrum from pose estimation to affordances, and on to self-supervised descriptors.

## Key contributions / claims
- **Network representations of rotation**: Euler angles are unusable because of gimbal lock; the recommendation is rotation matrices (SVD projection back onto $SO(3)$, the same trick as in ICP) or the 6D representation (Gram-Schmidt), with geodesic distance as the loss rather than L2 on Euler angles.
- **Symmetry → distributional output**: when a textureless mug is occluded, the rotation angle cannot be determined, and forcing a single point output leads to gradient conflicts; the network should instead output a probability distribution over $SO(3)$.
- **Distributions over $SO(3)$**: the Bingham distribution is a natural distribution on the unit quaternion sphere $S^3$ (a Gaussian restricted to the sphere) and inherently satisfies the antipodal symmetry $\mathbf{q}\equiv-\mathbf{q}$; Deep Bingham Networks predict its parameters end to end.
- **BOP benchmark**: the evaluation standard for 6D pose; interestingly, RGB-D geometric methods (the ICP family) went unsurpassed by deep learning for a long time.
- **The affordance perspective (Gibson)**: the goal of perception is not "what the object is like" but "what I can do"; GPD/Dex-Net feed the local point cloud/depth image of each grasp candidate into a CNN for scoring, require no CAD models, and train on synthetic simulation data (success is defined by a shake test).
- Two other routes: kPAM semantic keypoints (heatmap representation) + Dense Object Nets (self-supervised contrastive loss, with category-level semantics emerging).

## Involves
- Entities: [[Ken Goldberg]] · [[Russ Tedrake]] · [[MIT]]
- Concepts: [[6-DoF Pose Estimation]] · [[Grasp Synthesis]] · [[Affordance]] · [[Iterative Closest Point (ICP)]] · [[Rigid Body Transforms]]
- [[Self-Supervised Learning]]

## Related sources
- Previous lecture: [[RM L16 - Deep Perception and Object Segmentation]] · Next lecture: [[RM L18 - Visuomotor Policies and Behavior Cloning]]
- Geometric perception foundations: [[RM L07 - Geometric Perception and Depth Sensing]] · [[RM L08 - Point Cloud Registration and ICP]] · Grasping: [[RM L06 - Grasp Selection and Force Closure]]

> For details, see the original: `source_path`.
