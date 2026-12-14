---
type: concept
aliases:
  - DOM
  - Deformable Manipulation
  - Deformable Object Dynamics Manipulation
domains: [Surgery Robotics, Robotics]
tags:
  - concept
  - manipulation
  - deformable
  - surgical
updated: 2026-11-02
sources: 6
---

# Deformable Object Manipulation

Robotic manipulation techniques for deformable objects with infinite-dimensional state spaces, including cloth, rope/cable, soft tissue, and so on. Unlike rigid-body manipulation, the shape of a deformable object changes after every contact, which makes state estimation and planning extremely difficult. It is one of the most challenging subfields of [[Robot Manipulation]] and also a core challenge for surgical robots.

## Why It Matters

- Surgical scenarios (suturing, grasping soft tissue, retracting bowel) almost all involve deformable objects, making this a mandatory hurdle for deploying autonomous surgery.
- Industrial scenarios (cable routing, cloth folding) have a huge demand for deformable manipulation.
- It has driven the development of dedicated simulation tools ([[Position-Based Dynamics (PBD)]]) and datasets ([[CRCD Dataset]]).

## Variants/Lineage

- **Deformable Linear Objects (DLO)**: ropes, sutures, cables; see [[Deformable Linear Objects (DLO)]].
- **Cloth manipulation**: planar deformations such as folding, spreading, and hanging. Existing sim-to-real garment-folding methods are mostly parameterized primitives for pick / place / fling (UniFolding, Cloth Funnels, UniGarmentManip); [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation|Instant-Fold]] switches to a demonstration-conditioned closed-loop policy and explicitly treats "the same task has multiple valid ways of doing it" (manipulation mode) as the task interface.
- **Soft tissue manipulation**: needs to be combined with force feedback; a challenge specific to surgical robots.
- **Fluid / gel**: more extreme deformation, often beyond the capabilities of current robots.

## vs. Adjacent Concepts

| Concept | Difference |
|---|---|
| [[Deformable Object Dynamics]] | Focuses on dynamics modeling/simulation itself, without emphasizing control policies |
| [[Deformable Linear Objects (DLO)]] | The linear subclass of DOM, referring specifically to ropes/cables |
| [[Dexterous Manipulation]] | Focuses on multi-finger degrees of freedom; the object can be a rigid body |
| [[Pick and Place]] | Simple rigid-body grasping, with no deformation involved |

## Related

- [[Robot Manipulation]]
- [[Deformable Object Dynamics]]
- [[Deformable Linear Objects (DLO)]]
- [[Position-Based Dynamics (PBD)]]
- [[CRCD Dataset]]
- [[Imitation Learning]]
- [[Sim-to-Real Transfer]]
- [[Dexterous Manipulation]]
- [[Cross-Entropy Method (CEM)]]
- [[Compliance]]

## Appears in

- [[G-DOOM - Learning Latent Graph Dynamics]]
- [[Notes - Predictive Latent World Models]]
- [[Autonomous Dissection in Robotic Cholecystectomy]]: ⭐ a solution from the opposite direction: **instead of modeling the deformation, use the other hand to physically eliminate the degrees of freedom of the deformation** (pull until the boundary deviation is < 0.5 mm), downgrading dynamic tracking to quasi-static tracking
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]]: ⭐ two transferable conclusions: (1) generic visual features (DINOv3) are temporally inconsistent under large deformation, and this can be fixed by contrastive pretraining that uses **simulated particle identity as dense correspondence supervision** (tracking error 21.2 → 5.51 cm); (2) demonstrations convey "how to fold" more clearly than language does. The note's author maps this onto surgical soft tissue retraction / flap folding: differences in technique between surgeons are precisely manipulation modes
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]]: gradient-based planning for rope S-shaping and towel folding, swapping only the dynamics backend; PhysCoRe achieves the smallest Chamfer distance to the goal
