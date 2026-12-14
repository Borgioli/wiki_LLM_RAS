---
type: entity
category: system
aliases: [SOFA, SOFA Framework, Simulation Open Framework Architecture, SOFA Physics Simulation, SOFA FEM]
domains: [Surgery Robotics, Robotics]
tags: [system, physics-simulation, fem, soft-tissue, sim-to-real]
updated: 2026-09-20
sources: 1
---

SOFA (Simulation Open Framework Architecture) is an open-source interactive physics simulation framework (Faure et al., 2012) with a focus on biomechanics and robotics; its core is finite element (FEM) soft-body simulation. In this vault it is the engine with which [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] generates training data for its [[Occupancy Network|occupancy network]]: it **turns "cuttable deformable tissue" into a data source that can be sampled in batches**.

## Key facts

- **How AROPN uses it**: a tetrahedral co-rotational FEM force field, with material parameters taken from the hydrogel kidney model validation work of Melnyk et al. (2020); the vacuum gripper is modeled as a surface mesh constrained to the top of the tumor, which lifts the tumor along an open-loop square-root curve; the lift is paused step by step to save the $(K, M, T)$ surface meshes. Each patient yields **10,072** deformed / incised states, generated in about 1.7 h.
- **Cutting is not simulated continuously in SOFA**: the authors first "finish the cut" geometrically using virtual cutting planes (merging shared vertices outside the plane and treating the rest as already incised, and adding Perlin noise to randomize the cut surface), then feed the resulting meshes into SOFA for deformation. The planner only needs the state "after the cut", not the cutting process.
- **Reason for choosing it** (cited in the paper): SOFA has shown a sufficiently small sim-to-real gap for soft actuators and deformable object manipulation, and has already been used to train data-driven methods for tracking embedded tumors ([[LUDO]]). The overall gap quantified by AROPN: a centroid error of 0.92 mm in simulation → 2.14 mm in the real world.
- **Known blind spots**: in real experiments the tumor gets sucked into the suction cup, a phenomenon absent from the simulation; the authors also state explicitly that they did not separately quantify the sim-to-real accuracy of the physics simulation itself.

## Related

- [[Occupancy Network]] · [[LUDO]] —— the models it feeds
- [[Position-Based Dynamics (PBD)]] —— another soft-body simulation route that prioritizes real-time performance ([[Real-to-Sim Deformable Object Manipulation]] uses it for residual calibration)
- [[Isaac Sim]] · [[MuJoCo]] · [[ORBIT-Surgical]] —— general-purpose robot simulators, which generally do not handle topology changes
- [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Deformable Object Dynamics]]
- [[Franziska Mathis-Ullrich]] · [[Pit Henrich]] —— the research line that uses it as a data engine for occupancy networks

## Appears in

- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy]] —— physics engine for the PDD-stage training data (FEM + vacuum gripper constraint), 10,072 states per patient
