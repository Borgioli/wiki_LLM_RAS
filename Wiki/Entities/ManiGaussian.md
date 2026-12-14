---
type: entity
category: system
aliases:
  - ManiGaussian
domains:
  - Robotics
tags: []
updated: 2026-06-04
sources: 2
---

A representative work applying [[4D Gaussian Splatting]] to a [[World Model]] for robotic manipulation. By predicting future scene dynamics in a 3D Gaussian representation space, it provides a structured spatiotemporal world model for policy learning.

## Key facts

- **Core idea**: extend 3D Gaussian Splatting (3DGS) with a temporal dimension and learn a predictive model of "action → scene state change"; the policy plans or extracts features inside the Gaussian world model.
- **Difference from conventional pixel world models**: the 3DGS representation explicitly encodes geometric structure (position, shape, color) and has a more strongly interpretable geometric structure than implicit latent models such as RSSM; rendering can be done from any viewpoint.
- **Advantage in manipulation scenarios**: robotic manipulation depends heavily on precise 3D geometry (grasp points, collision detection), and a 3DGS world model naturally matches this need, outperforming pure 2D video prediction.
- **[[4D Gaussian Splatting]]**: a Gaussian representation over space (x/y/z) plus time, in which each Gaussian has a time-varying deformation field.
- **[[Deformable Object Dynamics]]**: follow-up extensions (such as [[SurgicalGaussian]]) apply the ManiGaussian approach to deformable tissue modeling.
- **Relation to [[SurgicalGaussian]]**: SurgicalGaussian is the counterpart of ManiGaussian in surgical scenes, handling tissue reconstruction under [[Deformable Object Dynamics]].
- **Limitations**: 3DGS optimization is slow (several minutes per scene), which makes online world model updates difficult; dense view coverage is required.

## Related

- [[4D Gaussian Splatting]] — the core representation of ManiGaussian
- [[World Model]] — ManiGaussian is a 3D world model for manipulation scenes
- [[Deformable Object Dynamics]] — direction of extension
- [[SurgicalGaussian]] — counterpart work for surgical scenes
- [[Dreamer]] — contrast: Dreamer uses an implicit RSSM, ManiGaussian uses explicit 3DGS
- [[Robot Manipulation]] — main application scenario
- [[Sim-to-Real Transfer]] — potential of 3DGS world models to assist sim-to-real

## Appears in

- [[Comprehensive Survey of World Models for Embodied AI]]
