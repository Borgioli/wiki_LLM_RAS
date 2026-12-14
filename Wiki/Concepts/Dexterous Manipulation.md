---
type: concept
aliases:
  - Dexterous Hand Manipulation
  - Multi-Fingered Dexterous Hand Manipulation
domains: [Robotics]
tags:
  - concept
  - manipulation
  - dexterous-hand
  - fine-motor
updated: 2026-08-03
sources: 8
---

# Dexterous Manipulation

The ability of a multi-fingered dexterous hand to perform fine object manipulation, including in-hand reorientation, precision pinching, flipping, rotating, and similar operations. Compared with a gripper, a dexterous hand has more degrees of freedom and can emulate the contact-rich manipulation of the human hand. It is widely recognized as a highly difficult subfield within [[Robot Manipulation]].

## Why It Matters

- One of the bottlenecks to real-world deployment of general-purpose robots: a large number of real tasks (suturing, assembly, household chores) require in-hand manipulation, not just pick-and-place.
- The high-dimensional action space plus hard-to-model contact dynamics limit traditional planning methods, which has driven the fusion of DRL and [[Imitation Learning]].
- New paradigms such as [[Diffusion Policy]] and [[Action Chunking]] are widely benchmarked in dexterous-hand settings.


## Prerequisites

- [[Robot Manipulation]] → [[Contact Mechanics]] → [[Tactile Sensing]] → (this concept)

Putting [[Tactile Sensing]] before this concept is deliberate: the dividing line between in-hand manipulation and pick-and-place is precisely **whether you need to know what is happening at the contact**. Inside the hand, vision is occluded by the fingers themselves, so touch goes from a "nice-to-have" to a prerequisite. This is also why hardware and algorithms in this direction must advance together.

## Variants/Lineage

- **In-hand manipulation**: in-hand reorientation without relying on external support such as a tabletop.
- **Bimanual manipulation**: cooperation between two arms/hands, with multiplied complexity.
- **Contact-rich assembly**: high-precision contact tasks such as peg insertion and screwing.
- **Teleoperation + IL**: [[Human Data]]-driven collection, followed by policy distillation with [[Imitation Learning]].

## vs. Adjacent Concepts

| Concept | Difference |
|---|---|
| [[Pick and Place]] | Simple pick-and-place, usually a single contact point, no in-hand manipulation required |
| [[Deformable Object Manipulation]] | Focuses on modeling object deformation, does not emphasize multi-finger degrees of freedom |
| [[Robot Manipulation]] | Parent concept, covering all manipulation subtasks |

## Related

- [[Robot Manipulation]]
- [[Imitation Learning]]
- [[Diffusion Policy]]
- [[Action Chunking]]
- [[Pick and Place]]
- [[Human Data]]
- [[Sim-to-Real Transfer]]
- [[Full-Stack Robotics]]
- [[Grasp Synthesis]] — source of the stability criteria for dexterous grasping (force closure / antipodal)
- [[DexMimicGen]]
- [[Egocentric Video]]
- [[Embodiment Gap]]
- [[Eureka]]
- [[ManiSkill]]
- [[Motion Retargeting]]
- [[Residual Reinforcement Learning]]
- [[Segment Anything (SAM)]]

## Appears in

- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]

## Next

- [[Imitation Learning]] -- the high-dimensional action space plus hard-to-model contact dynamics make traditional planning fail, so learning from demonstrations has become mainstream.
- [[Diffusion Policy]] · [[Action Chunking]] -- dexterous hands are the most common benchmark setting for these two paradigms.
- [[Human Data]] -- the problem of mapping the 21 keypoints of the human hand to the 6–24 DoF of a robot hand is most acute here.
