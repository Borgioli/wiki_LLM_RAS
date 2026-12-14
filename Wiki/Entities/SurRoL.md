---
type: entity
category: benchmark
aliases: [SurRoL, Surgical Robot Reinforcement Learning Simulation Platform, SurRoL Simulation Platform]
domains: [Surgery Robotics]
tags: [entity, simulator, benchmark, reinforcement-learning, dvrk]
updated: 2026-10-28
sources: 3
---

**SurRoL** is an open-source surgical robot simulation platform from a [[Chinese University of Hong Kong|CUHK]] team (Xu, Li, Lu, Liu, Dou, Heng; IROS 2021), centered on [[Reinforcement Learning|reinforcement learning]] and compatible with the [[dVRK (da Vinci Research Kit)|dVRK]]. It is the most commonly used task suite in surgical work on state-based RL and policy distillation.

## Key facts
- Provides laparoscopic manipulation tasks for the PSM / ECM; the commonly used ones are NeedleReach · GauzeRetrieve · NeedlePick · PegTransfer · NeedleRegrasp (in increasing order of difficulty; the last two are bimanual/handover tasks).
- The simulation gives access to exact, noise-free poses of all objects. This makes it a natural training ground for a [[Privileged Learning|privileged teacher]], but it is also the root of why "state-based results are hard to transfer directly to the real robot".
- The PDF of the original paper is in the raw layer at `Surgery Robotics/…/08_CUHK_med air (SurRoL)/` (no note yet; per §9, no separate card is created).

## Related
- [[ORBIT-Surgical]]: a similar surgical simulation platform (Isaac family), used by [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]]
- [[dVRK (da Vinci Research Kit)]]: the real hardware it is adapted to
- [[Sim-to-Real Transfer]]: the core research problem of the platform
- [[Teacher-Student Distillation]]: one of the most common ways of obtaining visual policies on it

## Appears in
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]]: the experimental platform for all five tasks; ⭐ pure visual RL (CURL / DrQv2) achieves close to 0% success on tasks of NeedlePick difficulty and above, which is direct evidence that "task-relevant objects are extremely sparse in surgical pixels"
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]]: its differentiable dVRK kinematics + rendering simulator reuses SurRoL's API and CAD models (open-source release promised, no link given)
