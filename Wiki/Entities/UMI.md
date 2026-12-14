---
type: entity
category: system
aliases: [UMI, Universal Manipulation Interface]
domains: [Robotics]
tags: [entity, robotics, data-collection, imitation-learning, manipulation]
updated: 2026-06-08
sources: 5
---
Universal Manipulation Interface: a handheld-gripper data collection device that lets a person hold a camera-equipped gripper and collect manipulation demonstrations directly, with no robot hardware in the loop, drastically lowering the cost of collecting demonstration data.

## Key facts
- Proposed by the research group of [[Shuran Song]] (Stanford/Columbia lineage), with authors including Cheng Chi; shares the same origin as [[Diffusion Policy]].
- **Handheld gripper + fisheye camera + SLAM localization**: a person holds the device and collects data directly, sidestepping the embodiment gap of teleoperation and its hardware cost; the collected trajectories can be used directly to train robot policies.
- It is the representative hardware of the low-cost real-world data collection route (vs. synthetic data from world models), and belongs with EgoMimic to the same "turn humans into robots" middleware approach.
- **Industry descendant**: the ~$400 Skill Capture Glove from [[Sunday]] directly inherits UMI's IP and design philosophy and is used for demonstration collection at household scale.

## Related
- [[Shuran Song]]
- [[Diffusion Policy]]
- [[Sunday]]
- [[Imitation Learning]]
- [[Teleoperation]]
- [[Human Data]]
- [[Embodiment Gap]]

## Appears in
- [[WhynotTV 5 - Danfei Xu on Robot Learning and Human Data]]
- [[Robotics]]
