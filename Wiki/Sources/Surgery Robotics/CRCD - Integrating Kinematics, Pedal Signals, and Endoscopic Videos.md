---
type: source
aliases:
  - Comprehensive Robotic Cholecystectomy Dataset
  - CRCD (paper)
domains: [Surgery Robotics]
source_path: "[[Notes_Comprehensive Robotic Cholecystectomy Dataset (CRCD) - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]"
authors: Ki-Hwan Oh*, Leonardo Borgioli*, Alberto Mangano, Valentina Valle, Marco Di Pangrazio, Francesco Toti, Gioia Pozza, Luciano Ambrosini, Alvaro Ducas, Miloš Žefran, Liaohai Chen, Pier Cristoforo Giulianotti (*co-first authors)
venue: ISMR 2024 (International Symposium on Medical Robotics); arXiv:2312.01183v3
date: 2023-12-02
tags: [dataset, cholecystectomy, dvrk, kinematics, pedal-signals, endoscopic-video, imitation-learning, uic, my-research]
updated: 2026-09-01
---

> ⚠️ This card describes the **paper**; for the dataset entity page see [[CRCD Dataset]] (to avoid same-name ambiguity, per §5.3).

## TL;DR

The first robotic [[Cholecystectomy|cholecystectomy]] dataset to record all three of **kinematics + pedal signals + timestamped endoscopic video** in synchrony. Seven surgeons experienced in robotic cholecystectomy each performed 3 ex vivo **pseudo-cholecystectomies** on **pig livers** (omitting the three steps of clipping, division, and extraction), with synchronized recording of: stereo endoscopic video (60 fps, 1280×720, **ROS timestamps burned into the bottom of the frame**), complete [[dVRK (da Vinci Research Kit)|dVRK]] kinematics (Cartesian and joint quantities of ECM/MTML/MTMR/PSM1/PSM2, ~100 Hz), and all pedal boolean states (clutch / camera / monopolar, ~230 Hz). Actually obtained: **kinematics 21 / pedals 18 / video 16** (losses due to video compression corruption and occasional Arduino shutdowns under high current). Two utility demos: **(1)** predicting clutch / camera activation from the Cartesian travel of each arm within a sliding window of 20 samples (~0.6 s), with L-GBM F1 of 0.8427 / 0.9256 respectively; **(2)** using Track-Anything to expand the annotations to 50,149 images (≈35×), raising pig liver segmentation AP from 16.0 → 51.9 and pig gallbladder from 10.7 → 49.4.

## Key contributions / claims

- **What it fills in is two channels, not an algorithm**: existing data either has only video and annotations ([[Cholec80]] / [[EndoNet (Cholec80)]] / [[CholecT50]] / the EndoVis series), or has kinematics but records **training-bench tasks rather than real procedures**, such as peg transfer / suturing ([[JIGSAWS]], Rivas-Blanco et al.). **Pedal signals have been widely ignored**, even though they are exactly what surgeons use to halt the arms, move the scope, and apply energy.
- ⭐ **The pedal is the latent action most easily lost in [[Imitation Learning|imitation learning]]**. Once the clutch is pressed, MTM and PSM are **decoupled**: the hand moves, the instrument does not. If demonstration data lack this channel, taking MTM as the action forces the policy to fit a false causality of "the input changes but the scene does not"; taking PSM as the action makes the high-frequency behavior of "repositioning the hands" disappear entirely, and the policy will believe that human hands can extend without limit.
- ⭐ **The camera pedal determines when the endoscope moves**, and as soon as the endoscope moves, the whole image shifts globally. For a [[World Model|world model]], **ego-motion and scene deformation must be modeled separately**, otherwise "the scope moved left" will be learned as "the tissue as a whole flowed right". By recording these three bits, CRCD in effect hands over the **ground truth for mode switching**.
- **Significance for PLWM**: both sides of the $(o_t, a_t, o_{t+1})$ triplet are complete: 60 fps stereo video + ~100 Hz PSM kinematics + calibrated intrinsics and extrinsics ([[Point Cloud|point clouds]] can be recovered directly). **JIGSAWS has no real tissue deformation, and Cholec80 has no actions**; CRCD is the only public data along this line that has both.
- **The synchronization mechanism can be used without ROS**: the timestamps are burned into the frames, so reading them out with OCR is enough to look up the kinematics and pedals; the two streams are matched by timestamp with **ε = 0.006 s**, and interpolation then fills in the lower-rate kinematics. The pedals themselves emit a signal only at the instant of pressing, so they must first be **interpolated into square-wave states** before they can be aligned.
- **The monopolar polarity is a trap**: the Valleylab Force 2 needs ≥1 mA to activate monopolar output, and it is energized only when the Arduino is set low / shorted to 0 V upon pedal press. Therefore, in Table I, **Monopolar Pedal State is recorded as False when activated**.
- **The kinematics are post-calibration**: a self-built ArUco calibration (originating from the same group's earlier BioRob work) + a Helper frame, so that when the SUJ moves only helper↔base needs to be updated; PSM records the pose **relative to the ECM tip**, which is naturally in the same coordinate frame as the endoscopic image.
- **The segmentation experiment demonstrates the effect of distribution rather than quantity**: expanding just **2** of the 16 video segments to 50,149 images was enough to triple AP; the key is that the new data contain, for the first time, tissue that is **being retracted, electrocauterized, deformed, and discolored**.
- ⚠️ **The clutch model is more like "detection" than "prediction"**: the feature is the difference in travel between the arm and the manipulator, and this difference appears only after the clutch has **already** been activated; whether there is a look-ahead offset between window and label is not explained in the main text (to be verified). The two have completely different downstream value: console automation must be prediction, otherwise the robot is always half a beat behind.
- ⚠️ **Be sure to check the PDF before citing any numbers from it**: the Table IV caption does not match the metric names in the table body, the ratios in the two camera rows of Table III are inconsistent with the division, the main text's reference to Table II when discussing frequency appears to be a typo, and 20 samples ↔ 0.6 s does not match the stated sampling rate. None of this affects the value of the dataset, but it does affect secondhand citation.
- **The preliminary work is only a utility demo**: the pedal prediction has no comparison with temporal models and no window-length sweep; the absolute segmentation AP values are still low (best 51.9 / 49.4). The three remaining challenges the authors themselves state are **incomplete recordings, imprecise kinematics caused by calibration, and reliance on practice-style scenarios**.

## Involves

- Entities: [[CRCD Dataset]] · [[Kihwan Oh]] · [[Leonardo Borgioli]] · [[Milos Zefran]] · [[Pier Cristoforo Giulianotti]] · [[University of Illinois Chicago (UIC)]] · [[dVRK (da Vinci Research Kit)]] · [[da Vinci]] · [[JIGSAWS]] · [[Cholec80]] · [[Peter Kazanzides]]
- Concepts: [[Cholecystectomy]] · [[Imitation Learning]] · [[Surgical Data Science]] · [[Instance Segmentation]] · [[Teleoperation]] · [[Hand-Eye Calibration]] · [[Kinematic Calibration]] · [[World Model]] · [[Point Cloud]] · [[Surgical Phase Recognition]]

## Related sources

- [[Autonomous Dissection in Robotic Cholecystectomy]] — downstream work that directly consumes this dataset (SAM2 produces annotations on CRCD videos → merged into Expanded CRCD)
- [[Sensory Glove-Based Surgical Robot User Interface]] — the same group's console alternative, and **two sides of the same coin** with this paper's pedal/clutch modeling: this paper records what the pedal signals look like, while that one describes how to replace the pedals altogether
- [[Kihwan Defence (Source Card)]] — the big picture that strings dataset → perception → autonomous dissection into one dependency chain
- [[EndoNet (Cholec80)]] · [[CholecT50 (Data Splits and Metrics)]] — the points of comparison this paper uses to define the "video and annotations only" gap
- [[Cosmos-H-Surgical]] · [[Cosmos-Surg-dVRK]] — downstream consumers; CRCD is already in [[Open-H-Embodiment]] in LeRobot v2.1 format (`Surgical/uic/uic_crcd_lerobot`) and can be fed directly into this pipeline

> For details see the original: `source_path`. Local PDF [[Comprehensive Robotic Cholecystectomy Dataset (CRCD) - Integrating Kinematics, Pedal Signals, and Endoscopic Videos.pdf]]. Code https://github.com/Borgioli/crcd_ros . This card only synthesizes and cross-references; it does not reproduce the full text.
