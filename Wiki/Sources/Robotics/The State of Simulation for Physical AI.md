---
type: source
domains: [Robotics]
source_path: "(No raw note -- blog overview; key points are captured in this card)"
url: https://huggingface.co/blog/nvidia/state-of-simulation-for-physical-ai
authors: Johnny Nuñez Cano, Mitesh Patel, Asier Arranz, Lior Ben Horin, Raymond Lo (NVIDIA)
venue: Hugging Face Blog (NVIDIA)
date: 2026-07-21
tags: [simulation, isaac-sim, isaac-lab, mujoco, newton, physical-ai, nvidia, sim2real]
updated: 2026-07-27
aliases: [State of Simulation for Physical AI]
---

## TL;DR

A **panoramic guide to choosing a robotics simulation engine**: why physical AI cannot do without simulation, and where MuJoCo / MuJoCo Warp / Isaac Sim / Isaac Lab / Newton each fit. The core argument is that simulation **has gone from being an auxiliary tool for "debugging geometry and visualizing motion" to being part of the model development loop** -- used to generate perception datasets, train RL policies, collect demonstrations, augment real data, benchmark models, and test rare and adversarial scenarios.

## Key Contributions / Claims

- **The motivation is data**: LLMs/VLMs can feed on internet-scale corpora; robots cannot. Real-world collection is slow, expensive, risky, and sometimes infeasible because the task is destructive. Simulation scales up demonstration collection through GPU parallelism, producing thousands of hours of robot experience at very low cost.
- **The three-computer paradigm** (a very handy framework): the **training computer** (large GPU cluster, trains foundation models) · the **simulation computer** (GPU workstation/cluster, runs GPU-accelerated physics + RTX rendering to generate experience and sensor data) · the **onboard computer** (an edge device such as a Jetson AGX Thor-class unit, runs the policy at deployment). The three divide the work according to latency/throughput/accuracy/deployment requirements.
- **Key questions for selection**: Do you need a scalable synthetic data generation workflow? Do you need to do RL? Which sensors need to be supported? Which 3D asset formats are supported? How much environment fidelity and scale do you need?
- **Where each engine fits**:
  - **[[MuJoCo]]** — Accurate dynamics, contact-rich motion, model-based optimization; deterministic pipeline, well-defined inverse dynamics with contact, strong contact modeling, simulation in generalized coordinates. Not strong at photorealistic rendering or large-scale GPU parallelism.
  - **MuJoCo Warp (MJWarp)** — A GPU-accelerated version written in NVIDIA Warp; oriented toward **throughput** rather than single-step latency, batching multiple worlds in parallel and reducing CPU-GPU transfer bottlenecks, suited to large-scale policy training.
  - **Isaac Sim** — Built on Omniverse, with **OpenUSD** as the scene/data layer; PhysX high-fidelity physics + RTX photorealistic rendering + robotics-oriented sensor simulation (camera/depth/LiDAR/radar/segmentation); can ingest CAD, URDF, MJCF, USD, and real-world reconstructed assets.
  - **Isaac Lab 3.0** — ⭐ A notable architectural change: it is **now decoupled from Isaac Sim / Omniverse**, becoming a lightweight multi-backend robot learning framework. You can choose Isaac Sim + PhysX + RTX for the photorealistic, sensor-rich route, or use lightweight headless **Newton** physics for high throughput; for photorealistic sensors you can use the standalone OVRTX renderer, or use the Newton renderer for vision-based RL that requires massive numbers of environments.
  - **Newton** — An open-source, GPU-accelerated, extensible, **differentiable** physics engine, jointly developed by **NVIDIA + Google DeepMind + Disney Research** and governed under the Linux Foundation.
- Other commonly used engines mentioned: PyBullet · [[Drake]] · Genesis (alongside Isaac/MuJoCo, mainstream choices for humanoid and bimanual dexterous manipulation).

## Related Entities and Concepts

- Entities: [[NVIDIA]] · [[MuJoCo]] · [[Drake]] · [[Newton (physics engine)]] · [[Isaac Sim]] · [[Isaac Lab]] · [[Google DeepMind]]
- Concepts: [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Deep Reinforcement Learning]] · [[Contact Mechanics]] · [[Imitation Learning]]

## Related sources

- [[World Simulation with Video Foundation Models for Physical AI]] — The **other** simulation route from the same company: learned world models vs. the explicit physics engines in this article. Reading the two side by side clarifies the division of labor between "neural simulation vs. numerical simulation"
- [[Cosmos-Surg-dVRK]] — Explicit physics simulators struggle to model soft-tissue deformation, which is exactly the motivation for that work's turn to learned simulation
- [[6.4210 Robotic Manipulation (course)]] · [[6.8210 Underactuated Robotics (course)]] — [[Drake]]-based courses, the theoretical side of model-driven simulation
