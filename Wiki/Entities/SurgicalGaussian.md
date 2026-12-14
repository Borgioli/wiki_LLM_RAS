---
type: entity
category: system
aliases:
  - SurgicalGaussian
domains:
  - Surgery Robotics
tags:
  - 3dgs
  - dynamic-scene
  - endoscopic
  - deformable
updated: 2026-11-30
sources: 6
---

SurgicalGaussian, published by Xie et al. at MICCAI 2024, is the first deformable 3D Gaussian Splatting method designed specifically for **dynamic endoscopic surgical scenes**. Building on conventional static 3DGS, it introduces a tissue deformation field to achieve real-time novel view synthesis under the dynamic soft-tissue changes caused by surgical manipulation, providing a high-quality visual foundation for surgical scene reconstruction and [[World Model]] research.

## Key facts

- **Publication**: Xie et al., MICCAI 2024
- **Method**: Deformable 3D Gaussian Splatting (deformable 3DGS) + tissue dynamics modeling
- **Input**: Monocular/stereo endoscopic video (da Vinci video stream)
- **Core contribution**: Adapts the [[4D Gaussian Splatting]] idea to the challenges of large deformation, limited viewpoints and camera occlusion in surgical scenes
- **Evaluation**: Outperforms NeRF-based baselines on the EndoNeRF and StereoMIS datasets
- **Limitations**: Training is time-consuming and the real-time inference frame rate remains limited; reconstruction of tool-occluded regions is incomplete

## Related

- [[4D Gaussian Splatting]] — the general technical direction of dynamic Gaussian representations
- [[Deformable Object Dynamics]] — soft-tissue deformation is the core object of modeling
- [[SurgWM (Surgical Vision World Model)]] — also focuses on visual prediction in surgical scenes; a complementary direction
- [[World Model]] — SurgicalGaussian can serve as the visual rendering layer of a surgical world model
- [[dVRK (da Vinci Research Kit)]] — the data source platform
- [[ManiGaussian]] — a Gaussian world model for general robotic manipulation; a conceptual analogue

## Appears in

- [[Lit Review - Autonomous Surgery Robotics]]
- [[Notes - Predictive Latent World Models]]
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction|Free-SurGS]] — also 3DGS reconstruction of surgical scenes
