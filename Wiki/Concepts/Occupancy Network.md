---
type: concept
aliases: [Occupancy Network, Conditional Occupancy Network, Occupancy Function, Neural Occupancy, Point Cloud Occupancy]
domains: [Surgery Robotics, Robotics]
tags: [concept, 3d-representation, deformable-tissue, perception, sim-to-real]
updated: 2026-09-20
sources: 1
---
An **Occupancy Network** is an implicit 3D representation: a network $f(x \mid o)$ outputs, for any query point $x$ in space, whether that point is occupied by the object (or which semantic part it belongs to), where $o$ is the conditioning observation. A **conditional occupancy network** takes $o$ to be a partial surface [[Point Cloud|point cloud]] from a single view, so that one forward pass generates the object's **complete, deformed** 3D geometry from "the side that can be seen" -- with no initial alignment and no correspondences required. In this vault it appears in the form of [[LUDO]], and is extended in [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] to tissue that **gets cut open and changes topology**.

## Why it matters

- **What problem it solves / where it comes from**: Intraoperatively there is only the surface point cloud from a depth camera, while full 3D exists only in the preoperative CT. The traditional approach is to **register** the preoperative model to the point cloud -- [[Iterative Closest Point (ICP)|ICP]] assumes rigidity; CPD allows deformation but depends on initialization; data-driven deformation fields (V2S etc.) embed biomechanical priors but still require a rigid pre-alignment. Rigidly aligning a rigid prior to a deformable object is itself ill-posed; more fundamentally, deformable registration assumes **fixed topology**, and cutting is precisely what changes topology. Occupancy networks change the question being asked: instead of asking "how should the model be transformed onto the observation", they **generate the complete object directly, conditioned on the observation**, and the output is handed straight to the planner in place of the preoperative model.
- **What would happen if it disappeared** (counterfactual): The CSI comparison in AROPN gives half the answer -- ICP / CPD "slide" on the smooth ellipsoidal kidney surface, because the tumor is only a small protrusion of a handful of points in the point cloud, and the registration objective barely constrains it (centroid error 6.70 / 4.61 mm vs 3.08 mm for the occupancy network). The other half of the answer, from the PDD stage, is even harsher: without continuous inference of the complete 3D shape, one can only assume the tumor moves rigidly with the suction cup; as soon as the vacuum is switched on the tissue is stretched, and the Single-shot baseline cut into the tumor in all 4 trials.

## Prerequisites

- [[Point Cloud]] → [[Iterative Closest Point (ICP)]] → (this concept)

Why the order cannot be reversed: the value of occupancy networks only becomes visible when set against "what registration tries to do and where it fails". Without first understanding ICP's rigidity assumption and local minima, and CPD's dependence on initialization, one will misread occupancy networks as "yet another 3D reconstruction model", when the crux is actually **abandoning the whole correspondence-based way of posing the question**.

## Variants / lineage

- **Object-specific, fully supervised** (Henrich et al., IROS 2024, tracking tumors from partial point clouds): the training data involve no physics simulation, and real-world accuracy is limited.
- **[[LUDO]]** (Henrich, Mathis-Ullrich, Scheikl, IEEE T-RO 2025): generates training pairs with FEM simulation and comes with uncertainty estimation; guided needle puncture is validated on three deformable objects.
- **Cut-aware version** (AROPN 2026): the training data come from snapshots of the "after cutting" state in [[SOFA (Simulation Open Framework Architecture)|SOFA]] -- virtual cutting planes are placed according to the resection percentage, Perlin noise randomizes the cut surfaces, and a vacuum suction cup constraint lifts the tumor; two networks are trained by stage (CSI with four classes $K,C,M,T$; PDD with three classes $K,M,T$), with data generation and training done separately for each patient (about 10 h). A single inference takes 7.2 ms ($10^6$ query points).
- Known blind spots: it only recognizes appearances that occurred in simulation (real phenomena such as the tumor being sucked into the suction cup are outside the training distribution); it is patient-specific, and a zero-shot version that works across patients / is conditioned on preoperative CT is the next step listed by the authors.

## vs.

- **vs. [[Occupancy Measure]]**: same word, different things. The latter is the state-action visitation distribution $\rho_\pi(s,a)$ of a policy in reinforcement learning and has nothing to do with 3D geometry.
- **vs. NeRF / [[4D Gaussian Splatting]]**: those perform **reconstruction of unknown scenes** (recovering appearance and geometry from multiple views); an occupancy network estimates **the shape of a known object** -- it carries the strong prior that "this is a particular patient's kidney", and can therefore complete the unseen volume from a single view.
- **vs. deformable registration (CPD / V2S)**: registration outputs a transformation or deformation field and still requires initial alignment and fixed topology; an occupancy network outputs the object itself, in one forward pass, with no alignment, and can include incisions.
- **vs. [[World Model|world models]]**: an occupancy network is a **pure state estimator**, $f(\text{point cloud}_t) \to \text{geometry}_t$, with no actions and no time; it does not predict the next moment, it only answers "what does it look like now". This is exactly why AROPN needs to "stop and look again between cuts", and it is also the slot it leaves open for [[_PLWM (subtopic)|PLWM]].

## Related

- [[LUDO]] · [[SOFA (Simulation Open Framework Architecture)]] -- instantiation and data engine
- [[Deformable Object Dynamics]] · [[Deformable Object Manipulation]] -- what it serves
- [[Sim-to-Real Transfer]] · [[Domain Randomization]] -- the training data come entirely from simulation; the gap quantified by AROPN is a centroid error of 0.92 → 2.14 mm
- [[Autonomous Tumor Resection]] · [[Surgical Margin]] -- the downstream task and the quantity it must preserve
- [[Uncertainty Quantification]] -- LUDO's uncertainty output has been proposed as a signal for automatically triggering replanning (not yet implemented)

## Appears in

- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy]] -- cut-aware conditional occupancy network: two models for CSI / PDD; in the PDD stage, tumor centroid error 2.13 ± 1.04 mm and IoU 0.66 (rigid-assumption baseline 6.29 mm / 0.35)

## Next

- [[LUDO]] -- the perception core of AROPN is entirely an instantiation of it (network architecture, FEM data generation, ISS sampling, uncertainty); without reading it, one cannot tell how much of the 2.13 mm comes from the sim-to-real gap of the cutting simulation and how much is the limit of the occupancy representation itself.
