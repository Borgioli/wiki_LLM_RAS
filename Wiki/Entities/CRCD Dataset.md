---
type: entity
category: dataset
aliases:
  - CRCD Dataset
  - CRCD
domains:
  - Surgery Robotics
tags:
  - dataset
  - cholecystectomy
  - multimodal
  - kinematic-data
updated: 2026-11-30
sources: 15
---

CRCD Dataset is a multimodal robotic [[Cholecystectomy|cholecystectomy]] dataset released by [[Kihwan Oh]] and [[Leonardo Borgioli]] ([[University of Illinois Chicago (UIC)|UIC]] ECE Robotics Lab, PI [[Milos Zefran]]; clinical lead [[Pier Cristoforo Giulianotti]]): **7 surgeons experienced in robotic cholecystectomy each performed 3 ex vivo pseudo-cholecystectomies on porcine livers**, with synchronized recording of stereo endoscopic video, full [[dVRK (da Vinci Research Kit)]] kinematics, and all pedal signals. What makes it unique along this line of work in this vault is that it **has both real tissue deformation and an action channel** — [[JIGSAWS]] has kinematics but no real tissue, and [[Cholec80]] has real surgery but no actions. For the canonical source card, see [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]].

## Key facts

- **Publishers**: [[Kihwan Oh]] and [[Leonardo Borgioli]] (co-first authors, UIC ECE Robotics Lab)
- **Platform**: **first-generation da Vinci** + [[dVRK (da Vinci Research Kit)]] (not a complete Si system; the Si is only the endoscope that the same group switched to in later work)
- **Task**: **ex vivo pseudo-cholecystectomy** for robot-assisted gallbladder removal (porcine liver; performed following the UIC standardized technique but omitting three steps: clip application, duct/artery transection, and Endobag extraction)
- **Scale**: 7 surgeons × 3 trials = 21 trials; actually obtained **kinematics 21 / pedals 18 / video 16** (losses due to video compression corruption and occasional Arduino shutdowns under high current)
- **Modalities**: binocular endoscopic video (**60 fps, 1280×720**, ROS timestamps burned into the bottom of the frame) + full kinematics of ECM/MTML/MTMR/PSM1/PSM2 (~100 Hz) + boolean states of three pedals, clutch / camera / monopolar (~230 Hz)
- **Synchronization**: matched by timestamp with ε = 0.006 s, then interpolated; timestamps are burned into the frames, so reading them out with OCR allows back-lookup without a ROS environment
- **Annotations**: the original CRCD **contains no phase / step / tool presence annotations**; segmentation and keypoint annotations are released in **Expanded CRCD** (generated semi-automatically with Track-Anything and SAM2, then manually categorized)
- **Uses**: [[Imitation Learning]], surgical [[World Model|world models]], [[Instance Segmentation]], instrument pose estimation, pedal/clutch event modeling

## Related

- [[dVRK (da Vinci Research Kit)]] — data collection platform
- [[Kihwan Oh]] — dataset author
- [[University of Illinois Chicago (UIC)]] — releasing institution (⚠️ **Corrected**: this page originally listed Johns Hopkins, which has no basis in the raw sources)
- [[SRT-H]] — IL system on the same task (cholecystectomy), may use similar data
- [[Surgical Phase Recognition]] — main downstream task
- [[Surgical Anticipation]] — prediction task that depends on time-series annotations
- [[Human Data]] — the dataset represents expert surgical demonstrations
- [[Open-H-Embodiment]] — **already included**, see below

> ✅ **Now in Open-H (verified 2026-07-28)**: the [[Open-H-Embodiment]] repository contains `Surgical/uic/uic_crcd_lerobot`, i.e., a **LeRobot v2.1 format conversion** of CRCD. This means CRCD can now be fed directly into the surgical world model training pipelines of the [[Cosmos-H-Surgical]] family, without having to do format alignment yourself.
> (Both the name and the institution directory match; the vault's raw layer `Surgery Robotics/05_UIC/` also holds two papers, the original CRCD paper and Expanded CRCD.)
- [[Cholecystectomy]]
- [[Pier Cristoforo Giulianotti]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Segment Anything (SAM)]]
- [[University of Illinois Chicago (UIC)]]

> ⚠️ **Correction 2026-09-01**: three items previously recorded on this page, "da Vinci Si system", "stereo video 1080p", and "surgical phase / key step / tool presence annotations", are all inconsistent with the raw sources — the paper used a first-generation da Vinci, the video is 60 fps 1280×720, and there are **no phase / step / tool presence annotations** (that is a feature of the [[Cholec80]] family). Each has been corrected according to [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]. Before citing numbers from this page, please treat that source card as authoritative.

## Appears in

- [[Open-H-Embodiment]] (as one of the included datasets)
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — **canonical source card for this dataset (ISMR 2024 paper)**
- [[Autonomous Dissection in Robotic Cholecystectomy]] — downstream consumer: SAM2 produces segmentation annotations on CRCD video, which are merged into Expanded CRCD and made public
- [[Sensory Glove-Based Surgical Robot User Interface]] — same group, same platform; the pedal channel of this dataset and that paper's "replacing pedals with gestures" are two sides of the same coin
- [[Expanded CRCD]] — **source card for the expanded version of this dataset (JMRR 2024)**: segmentation/keypoint annotations, surgeon backgrounds, pedal intention recognition, and the MaskDINO comparison are all there
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]] — CRCD camera motion estimation baseline (running)
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction|Free-SurGS]] — envisioned test-time pose refinement
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|KV-EndoNeRF]] — reference for determining scale from kinematics
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] — diagnosing pose with optical flow residuals
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — online 3DGS with decoupled pose and map; does not by itself solve long-sequence pose collapse
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — CRCD camera motion estimation baseline: per-press median rotation error 1.70° (best among learning-based methods); whole-session hierarchical inference is dragged down by anchors on G_2
- [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting|NRGS-SLAM]] — rigidity weights + weighted PnP can be ported to CRCD stereo PnP; ECM stationary segments can serve as free deformation labels (suggested, not tried)
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — not run on CRCD; its windowed pose graph objective could replace block-wise hard anchor fusion
