---
type: concept
aliases:
  - Motion Control
  - Legged Locomotion
  - Legged Robot Locomotion
domains: [Robotics]
tags:
  - concept
  - locomotion
  - legged-robot
  - quadruped
  - DRL
updated: 2026-08-03
sources: 9
---

# Locomotion

Motion control technology for legged robots, covering core problems such as gait generation, balance maintenance, and terrain adaptation. Deep reinforcement learning (DRL) has achieved milestone breakthroughs on quadruped robots, with Boston Dynamics Spot, the Unitree Go series, and others already commercially deployed. It is one of the most mature areas of real-world DRL adoption in robotics.

## Why It Matters

- It proved that the DRL + [[Sim-to-Real Transfer]] route is feasible in the physical world, providing a methodological template for areas such as [[Robot Manipulation]].
- Quadruped robots have entered commercial scenarios such as industrial inspection and search-and-rescue exploration, making them a success story of [[Full-Stack Robotics]].
- Bipedal locomotion is a necessary stage on the way to humanoid robots and is a current research hotspot.


## Prerequisites

- [[Reinforcement Learning]] → [[Sim-to-Real Transfer]] → [[Domain Randomization]] → (this concept)

These three are precisely the recipe for success in this field, and their order is its history: legged locomotion was **the first large-scale successful validation of DRL + sim2real in the physical world**, and so it later became the methodological model for [[Robot Manipulation]]. If you read them in reverse, you will not understand why papers in this area are almost uniformly about training in simulation + zero-shot deployment on real hardware.

## Variants / Lineage

- **Quadruped**: Spot, Unitree Go1/Go2, ANYmal; currently the most commercially mature.
- **Biped**: Atlas, Unitree H1; more difficult, involving dynamic balance.
- **Hexapod**: high redundancy and good stability; engineering application scenarios exist.
- **Parkour / complex terrain**: jumping, climbing slopes, overcoming obstacles; DRL has demonstrated capabilities beyond those of hand-designed controllers.

## vs. Adjacent Concepts

| Concept | Difference |
|---|---|
| [[Robot Manipulation]] | Manipulation controls arms/hands to perform operations; Locomotion controls legs to move around |
| [[Sim-to-Real Transfer]] | Locomotion is one of the most important validation scenarios for sim-to-real |
| [[Domain Randomization]] | Locomotion makes heavy use of DR to improve sim-to-real robustness |
| [[Full-Stack Robotics]] | Locomotion is the underlying motion layer of a full-stack robotic system |

## Related

- [[Sim-to-Real Transfer]]
- [[Domain Randomization]]
- [[Robot Manipulation]]
- [[Full-Stack Robotics]]
- [[Embodied Intelligence]]
- [[Privileged Learning]]
- [[Imitation Learning]]
- [[Limit Cycle]] — a periodic gait is a limit cycle in state space
- [[Behavior Foundation Model (BFM)]]
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[Whole-Body Control (WBC)]]

## Appears in

- [[Survey of Real-World DRL Robotics Successes]]
- [[Topic-by-Topic Survey Suite]]
- [[Claude Plays Robotics]] (LLM as controller: limited but meaningful whole-body control on quadrupeds; extremely difficult on humanoids)
- [[Overthink Ep043 - Walking]]

## Next

- [[Humanoid Robotics]] —— the step up in difficulty from quadrupeds to bipeds, and also the bet where capital is currently most concentrated.
- [[Whole-Body Control (WBC)]] —— the model-based half; DRL is replacing some hand-crafted controllers, but not all of them.
- [[Quasi-Direct Drive]] —— the hardware prerequisite: this route works in large part thanks to changes in transmission design.
