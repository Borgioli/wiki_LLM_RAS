---
type: entity
category: system
aliases: [NavFoM, Navigation Foundation Model, Cross-Embodiment Navigation Foundation Model]
domains: [Robotics]
tags: [entity, robotics, navigation, VLN, foundation-model, cross-embodiment]
updated: 2026-06-08
sources: 3
---
A cross-embodiment Navigation Foundation Model that uses a single model to cover navigation tasks across multiple embodiments, including quadrupeds, drones, wheeled robots and vehicles.

## Key facts
- Core claim: a single model spanning embodiments, with the same weights performing navigation on quadrupeds / quadrotor drones / wheeled robots / vehicles, which demonstrates [[Cross-Embodiment Generalization]] in the navigation dimension.
- Part of the trend toward foundation models in the [[Visual Language Navigation]] (VLN) direction: it unifies VLN, object-goal navigation and safe navigation into one scalable backbone.
- A representative work in extending robot foundation models from manipulation/locomotion to **navigation**, paralleling the progress of [[Foundation Model]] on VLA.

## Related
- [[Visual Language Navigation]]
- [[Cross-Embodiment Generalization]]
- [[Foundation Model]]
- [[Locomotion]]

## Appears in
- [[Qwen-RobotNav (paper)]] (as a comparison baseline) · [[Qwen-RobotWorld (paper)]] (VLNVerse navigation data/benchmark)
- [[Topic-by-Topic Survey Suite]]
- [[Robotics]]
