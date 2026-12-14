---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_01_intro_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---

## TL;DR

Opening lecture of the semester. It defines "manipulation" as **controlling the environment through selective contact** (Matt Mason's fifth definition) and argues why it is far harder than walking: the state space expands from the robot itself to all objects in the open world. The technical throughline is bringing the rigor of control theory (difference equations, system block diagrams) into manipulation research, with [[Drake]] / pydrake as the toolchain.

## Key contributions / claims

- **Manipulation = controlling the environment through selective contact**: the best strategy is often to exploit contact actively (letting a plate slide in along the slots) rather than to avoid it.
- **The essential difference between manipulation and [[Locomotion]]**: in walking, the object being controlled is mainly the robot itself ($\dim \approx 2n$); the state in manipulation is $2n+6m$, where $m$ (the number of objects in the environment) tends to infinity in the open world.
- **Four dimensions of difficulty**: a high-dimensional open-world state, perception that requires semantic understanding, nonlinear/discontinuous contact mechanics, and task planning that spans both the continuous and discrete levels.
- **The key contribution of deep learning**: it provides an **implicit state representation**, in which the intermediate layers of the network learn a task-relevant encoding of the world state, bypassing object-by-object modeling; visuomotor policy $\pi:\mathcal{I}\to\mathcal{A}$.
- **Drake's design philosophy**: every component declares its state and dynamics as difference/differential equations $x[n{+}1]=f(x,u)$ → deterministic replay, Monte Carlo testing and unified composition, which is more rigorous than the pure message passing of ROS.
- **The HardwareStation abstraction**: a unified interface for simulation and real hardware, with "cheat ports" in simulation and three-stage validation (local simulation → remote simulation → real robot).
- TRI's full-stack case studies (dishwasher loading, supermarket picking) show the move from lab demos to industrial deployment in the open world, with generalization still the core bottleneck.

## Covers

- Entities: [[Russ Tedrake]] · [[MIT]] · [[Toyota Research Institute]] · [[Drake]] · [[Ken Goldberg]]
- Concepts: [[Robot Manipulation]] · [[Pick and Place]] · [[Locomotion]] · [[Behavior Cloning]] · [[Imitation Learning]]

## Related sources

- Next lecture: [[RM L02 - Robot Hardware and Motor Control]]
- Cross-course: [[UR L01 - Underactuation and Manipulator Equations]] (the opening lecture of Tedrake's other course, from the walking/underactuation perspective)

> For details, see the original: `source_path`.
