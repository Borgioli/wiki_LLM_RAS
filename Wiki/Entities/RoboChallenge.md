---
type: entity
category: benchmark
aliases: [RoboChallenge, Table30, Table30-v1, RoboChallenge Table30]
domains: [Robotics]
tags: [entity, benchmark, manipulation, generalist]
updated: 2026-06-21
sources: 1
---

The Table30-v1 benchmark of the real-robot manipulation challenge RoboChallenge (robochallenge.cn): 30 manipulation tasks across 4 robot embodiments (ARX5 / ALOHA / UR5 / Franka), split into two tracks, specialist and generalist.

## Key facts
- The **generalist track** is harder: for each embodiment, a single unified policy is trained to handle all of its tasks (rather than one dedicated model per task), which is closer to the real demand for a "general-purpose manipulation policy".
- [[Qwen-RobotManip]] ranks **first** in the generalist track (45% success rate / 59.83 process score, anonymous Lira_generalist), surpassing the runner-up DM0_generalist (37%/48.43) by 8pt SR / 11.4 process, a relative improvement of about 20%.
- Used as a real-robot yardstick for the cross-task and cross-embodiment generalization ability of VLA foundation models; unlike simulation benchmarks (LIBERO / RoboTwin), it is closer to deployment conditions.

## Related
- [[Qwen-RobotManip]]
- [[π₀ (pi-0)]] · [[GR00T N1]] (track reference baselines pi05_generalist / GR00T-MULTI)
- [[Robot Manipulation]] · [[Cross-Embodiment Generalization]] · [[Vision-Language-Action Model (VLA)]]

## Appears in
- [[Qwen-RobotManip (paper)]]
