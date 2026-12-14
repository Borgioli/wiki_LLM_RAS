---
type: concept
aliases:
  - Privileged Learning
domains:
  - Robotics
tags:
  - training-paradigm
  - teacher-student
  - sim-to-real
  - knowledge-distillation
updated: 2026-10-25
sources: 5
---

**Privileged Learning** is a learning paradigm that **separates training from deployment**: during training there is a **teacher policy** that has access to **privileged information** unavailable at deployment, such as precise object poses, terrain height maps and contact forces in simulation; at deployment, a **student policy** performs the task relying only on actually observable quantities (e.g., camera images, IMU), having learned from the teacher through distillation.

## Why It Matters

- **A core technique of [[Sim-to-Real Transfer]]**: simulation provides a wealth of privileged information for free (exact states, collision detection), and a directly trained policy that depends on this information cannot be transferred; Privileged Learning lets the student policy learn in simulation to "act with the same quality without knowing the exact state".
- **Decoupling perception from control**: the teacher provides "oracle"-level state information, and what the student learns is a pure control policy; once separated, perception (how the student estimates state from images) and control can be optimized independently.
- **Representative systems**: locomotion control of the Anybotics ANYmal quadruped robot (Kumar et al.) is a classic case of Privileged Learning + [[Domain Randomization]] combined to achieve high-quality sim-to-real; next-generation robot foundation models such as [[GR00T N1]] also adopt similar ideas.

## Variants / Lineage

- **DAgger + teacher distillation**: the teacher provides action labels on the states the student actually visits (similar to DAgger), but the teacher itself computes them using privileged information.
- **Asymmetric Actor-Critic**: within an RL framework, the Critic can access privileged information (providing more accurate value estimates), while the Actor uses only observable quantities; the two are trained asynchronously.
- **Knowledge Distillation**: privileged learning in the broad sense, where the teacher is a large/complex model and the student is a lightweight deployable model; Privileged Learning specifically refers to the dimension of **privileged information** rather than **model size**.
- **Sensor Dropout**: randomly dropping certain sensor inputs during training, forcing the policy to learn to execute robustly when some information is missing; a lightweight approximation of Privileged Learning.

## vs.

- Versus **[[Domain Randomization]]**: Domain Randomization improves robustness by randomizing environment parameters and does not explicitly distinguish teacher from student; Privileged Learning achieves transfer through information asymmetry. The two are often combined (first train to stability with Privileged Learning, then add Domain Randomization to improve robustness).
- Versus **[[Imitation Learning]]**: in IL the teacher provides *action* supervision, whereas in Privileged Learning the teacher provides *additional state information* to assist policy learning; the difference is that privileged information comes from sensors/simulation rather than human demonstrations.
- Versus **direct Sim-to-Real Transfer methods**: direct sim-to-real does not distinguish the sources of training information; Privileged Learning explicitly models "which information is available only at training time", making the design more systematic.

## Related

- [[Sim-to-Real Transfer]] — the most important application scenario of Privileged Learning
- [[Domain Randomization]] — a sim-to-real technique often used alongside it
- [[Imitation Learning]] — a related learning paradigm
- [[GR00T N1]] — a next-generation robot foundation model adopting the Privileged Learning approach
- [[Robot Manipulation]] — a typical application area
- [[Embodied Intelligence]] — the macro framework
- [[Residual Reinforcement Learning]]

## Appears in

- [[Survey of Real-World DRL Robotics Successes]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — privileged learning on a surgical robot: the teacher's privileged information is the **true joint angles** in simulation, while the student has only the biased readings of the cable-driven dVRK; Table VI shows that the student fails to learn when given no vision at all (0/10)
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]] — privileged information = all object poses in [[SurRoL]]; the student has only ECM RGB + PSM gripper coordinates. ⚠️ The teacher's own success rate is not reported, so it is impossible to judge how far the student is from the upper bound
