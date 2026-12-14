---
type: concept
aliases:
  - 4D Gaussian Splatting
  - Gaussian Splatting for Robotics
  - 3DGS
  - 3D Gaussian Splatting
  - Gaussian Splatting
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-11-30
sources: 10
---

**4D Gaussian Splatting (4DGS)** is a temporal extension of 3D Gaussian Splatting (3DGS). It represents a deformable scene as a set of 3D Gaussian primitives with a time-dependent deformation field, achieving spatiotemporally consistent dynamic scene reconstruction and novel view synthesis. Each Gaussian primitive carries position, rotation, scale, opacity, and color attributes, which are optimized from multi-view video via differentiable rendering, while the deformation field models the displacement and deformation at each time step.

## Why It Matters

Surgical scenes (laparoscopy, endoscopy) have the following properties that make 4DGS particularly suitable: (1) continuous soft-tissue deformation; (2) restricted viewpoints of monocular/binocular endoscopes; (3) high demands on accurate 3D reconstruction (surgical navigation, tool detection). Representative work: **SurgicalGaussian** (3DGS for tissue deformation), **Endo-4DGS** (dynamic endoscopic scenes), **SurgTPGS** (surgical tissue phantom). In addition, 4DGS is regarded as a candidate solution for the Real-to-Sim pipeline and for the observation space of a [[World Model]], as it can turn real surgical video into a high-fidelity simulation environment.


## Prerequisites

- [[Deformable Object Dynamics]] → (this concept)

The prerequisite points to **the phenomenon it has to explain** rather than to any computer graphics foundation: the place of 4DGS in this vault is soft-tissue reconstruction and Real-to-Sim in surgery, not novel view synthesis as such. Only once you know that a deformable body has infinitely many degrees of freedom, and that material parameters cannot be identified in living tissue, can you see what is being traded by the choice to "skip the physical parameters and fit the deformation field directly from multi-view video".

## Variants / Lineage

- **3D Gaussian Splatting (3DGS, Kerbl et al. 2023)**: the foundational method for static scenes, achieving real-time (~100 fps) high-quality novel view synthesis; it became the basis for all subsequent 4D extensions.
- **4D-GS / Deformable 3DGS**: introduces a time-dependent deformation field that offsets primitive position/rotation/scale at each time step.
- **[[SurgicalGaussian]]**: dedicated to surgical scenes, handling surgery-specific challenges such as specular highlights, bloodstains, and tool occlusion.
- **Endo-4DGS**: endoscopic video reconstruction, handling monocular depth uncertainty.
- **[[ManiGaussian]]**: Gaussian scene representation for robot manipulation, used for manipulation policy learning.

## vs.

- **vs. NeRF (Neural Radiance Field)**: NeRF encodes the scene with an implicit MLP and renders slowly (requiring per-pixel ray marching); 3DGS/4DGS use explicit primitives, render in real time, and model deformation more directly.
- **vs. [[World Model]] (latent space)**: 4DGS models explicitly in pixel/geometry space, which is highly interpretable but computationally expensive; a World Model models in latent space, which is fast but not interpretable; 4DGS can serve as a high-fidelity observation generator for a World Model.
- **vs. [[Position-Based Dynamics (PBD)]]**: PBD is physics-driven deformation simulation, with physical priors but a gap from reality; 4DGS fits deformation from data, unconstrained by physics but closer to real observations.

## Related

- [[SurgicalGaussian]]
- [[ManiGaussian]]
- [[World Model]]
- [[Sim-to-Real Transfer]]
- [[Position-Based Dynamics (PBD)]]
- [[Deformable Object Dynamics]]
- [[Isaac Sim]]
- [[NVIDIA]]
- [[Robot Manipulation]]
- [[Surgical Phase Recognition]]

## Appears in

- [[Lit Review - Autonomous Surgery Robotics]]
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Notes - Predictive Latent World Models]]
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction|Free-SurGS]] — estimates pose by aligning projected optical flow with RAFT, removing 3DGS's dependence on SfM
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] — unified spatiotemporal 4DGS + optical flow constraint + rational wavelet multi-band loss
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — voxel-anchor redundancy removal + saliency-adaptive growth for feed-forward 3DGS
- [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting|NRGS-SLAM]] — deformable 3DGS placed inside SLAM: canonical + deformation field, with deformation probability soft-gating the amount of deformation

## Next

- [[Position-Based Dynamics (PBD)]] — the opposing route: physics-driven, with priors but a gap from reality; 4DGS is data-driven and close to the observations but unconstrained by physics. Real-to-Sim residual calibration is precisely an attempt to get both.
- [[World Model]] — 4DGS can serve as its high-fidelity observation generator: explicit modeling in pixel/geometry space (interpretable, slow) vs. latent space (fast, not interpretable).
- [[SurgicalGaussian]] — a concrete realization in the surgical domain, dealing with surgery-specific pitfalls such as specular highlights, bloodstains, and tool occlusion.
