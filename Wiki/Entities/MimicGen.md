---
type: entity
category: system
aliases:
  - MimicGen
domains:
  - Robotics
tags: []
updated: 2026-06-04
sources: 4
---

A synthetic data expansion tool that automatically generates large-scale, diverse trajectory datasets from a small number of human teleoperation demonstrations, greatly reducing the data collection bottleneck in robot manipulation research.

## Key facts

- **Origin**: Jointly released by Stanford University + [[NVIDIA]]; led by Ajay Mandlekar; published at CoRL 2023.
- **Core idea**: Decompose demonstrations into object-centric "segments", and adapt each trajectory segment to a new initial state via rigid-body transformations: after object poses change, the trajectory is re-solved with IK.
- **Augmentation effect**: Thousands of high-quality synthetic trajectories can be generated from ~200 human demonstrations, with success rates on multi-task manipulation close to those of training on the full set of real data.
- **Compatibility**: Works seamlessly with policy frameworks such as [[ACT (Action Chunking with Transformers)]] and [[Diffusion Policy]]; built on the Robosuite simulation environment.
- **Limitations**: Relies on the rigid-body assumption; augmentation is of limited effectiveness for non-rigid tasks such as [[Deformable Object Dynamics]] (ropes, cloth).
- **Impact**: Made "a few demonstrations → 100x synthetic data" a standard pipeline, and advanced the approach of building large-scale cross-robot datasets in the style of [[Open X-Embodiment]].
- **[[Sim-to-Real Transfer]]**: The synthetic data is generated in simulation, so additional handling of the sim-to-real gap is required before deployment on real robots.

## Related

- [[Imitation Learning]] — MimicGen is a data augmentation tool for behavior cloning
- [[ACT (Action Chunking with Transformers)]] — a common companion policy
- [[Diffusion Policy]] — another common companion policy
- [[Sim-to-Real Transfer]] — the core challenge for synthetic data
- [[Deformable Object Dynamics]] — the boundary of MimicGen's applicability
- [[Open X-Embodiment]] — a large-scale cross-robot dataset; MimicGen follows a similar line of thinking
- [[NVIDIA]] — co-releasing institution
- [[Robot Manipulation]] — main application domain
- [[Domain Randomization]] — used together with MimicGen to handle sim-to-real
- [[DexMimicGen]]

## Appears in

- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
