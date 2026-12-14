---
type: concept
aliases:
  - Domain Randomization
domains:
  - Robotics
  - Projects
tags:
  - sim-to-real
  - robustness
  - training-paradigm
updated: 2026-11-02
sources: 17
---

**Domain Randomization** means **randomizing the appearance and dynamics parameters of the environment** (lighting color, material texture, camera pose, object mass/friction/damping, etc.) while training a policy in simulation, forcing the policy to learn features that are robust to these variables, so that the unseen parameters encountered during real-world deployment still fall within the training distribution.

The core assumption: if the training distribution is wide enough (covering the real parameters), then the real world is just one sample from the randomized parameter space.

## Why It Matters

- **Lowers the cost of [[Sim-to-Real Transfer]]**: it requires neither precise simulation calibration (system identification) nor large amounts of real-world data; randomization "covers" the uncertainty in the real parameters.
- **[[ORBIT-Surgical]] / [[Isaac Sim]]**: surgical simulation platforms use Domain Randomization to randomize the deformation parameters of surgical tissue, lighting, and instrument appearance, generating diverse training data that supports the sim-to-real transfer of surgical policies.
- **Boardgame Robot ([[Projects]])**: in the board game robot project, the board square colors, lighting, and camera angle are all randomization targets, improving the robustness of vision-based grasping.
- **OpenAI Dactyl (2019)**: used extreme Domain Randomization to train a fingertip dexterous manipulation policy in simulation and successfully transferred it to a real Shadow Hand; it is the landmark demonstration of Domain Randomization.


## Prerequisites

- [[Sim-to-Real Transfer]] → (this concept)

There is only one prerequisite, but it has to be this one: DR is not a standalone method but a **strategic choice** within sim-to-real: give up precise calibration and rely on distribution coverage instead. Discussed outside the sim-to-real context, DR degenerates into "data augmentation", which is exactly the misconception that §vs. sets out to clear up.

## Variants / Lineage

- **Visual randomization (Visual DR)**: randomizes texture, color, lighting, and background; mainly targets the visual perception gap.
- **Dynamics randomization (Dynamics DR)**: randomizes mass, friction, and motor gains; targets the control gap.
- **Adaptive Domain Randomization (ADR)**: proposed by OpenAI; starts from a low level of randomization and automatically widens the randomization range according to policy performance (curriculum-style DR).
- **System Identification (SysID)**: the contrasting direction: measure the real parameters precisely and match them precisely in simulation to reduce the gap; this is the opposite of DR's "wide coverage" approach, and each has its own applicable scenarios.
- **Combined with [[Privileged Learning]]**: first use Privileged Learning to stabilize training, then use DR to improve robustness to varied real-world conditions; this is currently the standard pairing for hand and legged robots.

## vs.

- vs. **[[Privileged Learning]]**: DR widens the coverage of the training distribution; Privileged Learning separates the information access available at training and deployment; the two address different subproblems of sim-to-real and are usually used together.
- vs. **Domain Adaptation**: Domain Adaptation has target-domain data and closes the gap with adversarial training/statistical alignment; DR has no target-domain data and relies on randomization to "blanket" the real world.
- vs. **Data Augmentation**: data augmentation mainly operates on images at the level of an offline dataset; DR operates at the level of the physics/rendering parameters of the simulation environment, affecting the entire trajectory distribution seen by the policy.

## Related

- [[Sim-to-Real Transfer]] — the primary application target of Domain Randomization
- [[Privileged Learning]] — a sim-to-real technique often used alongside it
- [[ORBIT-Surgical]] — a surgical simulation platform that uses DR to generate training data
- [[Isaac Sim]] — a mainstream DR simulation platform (NVIDIA)
- [[Imitation Learning]] — a learning paradigm that benefits from DR data augmentation
- [[Robot Manipulation]] — a core application area of DR
- [[Embodied Intelligence]] — the overarching framework
- [[Eureka]]
- [[Exploration vs Exploitation]]
- [[ManiSkill]]
- [[Residual Reinforcement Learning]]
- [[RoboTwin]]

## Appears in

- [[Boardgame Robot Arm Plan]]
- [[Survey of Real-World DRL Robotics Successes]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — a surgical instance: joint offsets of ±0.05 rad (fixed within an episode) + camera pose ±2 cm / ±10° + per-step observation noise; it explicitly does not replicate the structure of the real errors and instead uses an unstructured distribution that "envelops" them; viewpoint robustness at ±3 cm is 65% vs ACT 35%
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] — cut-surface randomization (dual-frequency Perlin noise perturbing the incised vertices, low frequency ≤ 3 mm, high frequency 0–1 mm) is an instance of DR applied to "cutting geometry": centroid error 2.35 → 2.13 mm, IoU 0.65 → 0.66, a modest improvement with a slightly larger standard deviation: better on average but less stable
- [[SuperMimic]] — randomized parameters are fed as sim context into a deterministic world model; push randomization was removed because it is discontinuous
- [[SimRetract - Zero-Shot Sim-to-Real Retractor Take-Over]] — **the contrasting route**: the authors explicitly do not randomize the whole scene; instead, they use SAM 3 masks to delete the environment from the input and then randomize the **failure modes of the perception pipeline** (mask erosion/leakage, depth flying points, gross normal errors, total dropout at close range). ⚠️ The paper makes no direct comparison with "heavy scene randomization"; it only shows that this route is feasible

## Next

- [[Privileged Learning]] — the current standard for quadrupeds/humanoids is to combine the two: first use privileged information to stabilize training, then use DR to gain robustness.
- [[Cross-Embodiment Generalization]] — an upgraded version of the generalization demand: DR spans a parameter distribution within the same embodiment, whereas going across embodiments requires spanning the structure itself.
- [[Residual Reinforcement Learning]] — the fallback when you concede that the gap cannot be fully closed: learn only the residual on the real robot.
