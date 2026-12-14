---
type: concept
aliases:
  - PBD
  - Position-Based Dynamics
  - Position-Based Dynamics (PBD)
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-11-02
sources: 5
---

**Position-Based Dynamics (PBD)** is a constraint-driven method for real-time physics simulation. It iteratively projects to satisfy constraints (distance preservation, volume preservation, collision non-penetration, etc.) directly in position space (rather than force/acceleration space), trading some physical accuracy for computational speed and numerical stability to achieve real-time performance at the level required for games and surgical simulation.

## Why It Matters

PBD is the physics core of Real-to-Sim Deformable Object Manipulation (DOM) pipelines for surgical scenes. Its real-time performance (> 30 fps) allows it to serve as the online physics core of a simulation environment, whereas FEM can often only run offline. In [[ORBIT-Surgical]] and [[Sim-to-Real Transfer]] pipelines, PBD-simulated tissue models are aligned with real tissue measurements through **residual mapping calibration** (residual correction), narrowing the sim-to-real gap. [[Isaac Sim]] (NVIDIA PhysX) has a built-in GPU-accelerated PBD solver that supports massively parallel simulation.

## Variants / Lineage

- **Basic PBD** (Müller et al. 2007): iterative Gauss-Seidel projection of distance constraints + collision constraints; the most widely used version.
- **Extended PBD (XPBD)**: introduces a compliance parameter that decouples constraint stiffness from the iteration count/time step, giving better physical interpretability.
- **GPU-PBD (PhysX / Flex)**: massively parallelized; adopted by [[NVIDIA]] [[Isaac Sim]] and supports batched parallel simulation of RL environments.
- **PBD + residual calibration**: learns a residual correction model on top of PBD to compensate for systematic error; a key extension for Real-to-Sim DOM.

## vs.

- **vs. FEM (Finite Element Method)**: FEM is physically accurate and can provide stress/strain fields, but is slow to compute (on the order of ms/step); PBD sacrifices accuracy for real-time speed (μs/step) and is suited to online simulation and control.
- **vs. [[4D Gaussian Splatting]]**: PBD is physics-driven with interpretable parameters; 4DGS fits deformation from data, staying closer to real observations but without physical constraints.
- **vs. learned deformation models**: PBD has an explicit physical prior and extrapolates more stably when data is scarce; learned models need large amounts of data but can capture complex behaviors that PBD cannot model (e.g., viscoelasticity, hysteresis).

## Related

- [[Deformable Object Dynamics]]
- [[Sim-to-Real Transfer]]
- [[ORBIT-Surgical]]
- [[Isaac Sim]]
- [[NVIDIA]]
- [[4D Gaussian Splatting]]
- [[Deformable Linear Objects (DLO)]]
- [[World Model]]
- [[dVRK (da Vinci Research Kit)]]
- [[G-DOOM]]
- [[Deformable Object Manipulation]]

## Appears in

- [[Notes - Predictive Latent World Models]]
- [[Real-to-Sim Deformable Object Manipulation]]
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] -- FleX (GPU-PBD particle cloth) generates about 80K garment-folding trajectories + 40K random deformations. ⭐ Particle identity is used here as a **dense correspondence label for representation learning**, not merely as a source of dynamics
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]] -- Contrast: chooses an MPM continuum constitutive model rather than PBD / spring-mass, making material parameters comparable across objects
