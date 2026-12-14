---
type: concept
aliases:
  - Hand-Eye Calibration
  - Hand-Eye Transformation
  - AX=XB
domains:
  - Surgery Robotics
  - Robotics
tags: [concept, calibration, hand-eye, perception, autonomous-surgery]
updated: 2026-11-30
sources: 19
---

**Hand-Eye Calibration** solves for the **homogeneous transformation between the camera coordinate frame and the robot coordinate frame**. Only when the two frames are well aligned can the robot translate "that position seen in the camera" into a command it can execute.

> ⚠️ **This is not the same thing as [[Calibration]]**. The [[Calibration]] page in this vault is about **confidence calibration** in the machine learning sense (ECE / temperature scaling); this page is about **geometric calibration** in the robotics sense. Chinese uses near-interchangeable words for "calibration" in both cases, but the two have no technical relationship whatsoever. Whenever "calibration" is mentioned in the context of [[Surgery Robotics]], it most likely refers to this page or to [[Remote Center of Motion (RCM)|RCM]] / kinematic calibration.

## Why it matters

**It is a prerequisite for autonomous surgery, yet it can be inaccurate during teleoperation.** This asymmetry is the key to understanding the whole research direction: in teleoperation the human eye watches the screen and the hand automatically compensates for the mismatch, so the clinical da Vinci uses sensorized SUJs to update hand-eye automatically, and **an inaccuracy of up to about 5 cm is good enough**; once automation enters the picture, all motion commands are generated from endoscopic visual information, and no one compensates for those 5 cm on the machine's behalf. See Caveats on the First-Generation dVRK.

**It also moonlights as an absorber of other errors**. In cable-driven robots such as the [[dVRK (da Vinci Research Kit)]], the encoders are mounted next to the actuators rather than at the joints, so joint angles are inferred through the transmission kinematics, and the error varies over time as the cables wear. One mainstream approach (Richter et al. 2022) is to **lump these errors into a single supplementary homogeneous transformation** and estimate it online together with hand-eye. The benefit is that the physical origin of the errors does not need to be explained; the cost is that this lumped quantity is **no longer protected by physical constraints** (a typical symptom: the estimator only minimizes the 2D pixel association error and ignores the RCM, leading to inconsistent translation components and a mirrored overlay of the tool skeleton).

## Lineage / variants

- **Classical solutions**: $AX=XB$ (Shiu & Ahmad 1989) or $AX=YB$ (Zhuang et al. 1994). Different representations (dual quaternions / Lie groups / screw motions / Kronecker operators) determine whether rotation and translation are estimated sequentially or simultaneously. **Their common weakness is the need for an external calibration object**, which is unrealistic in the confined surgical field of MIS.
- **Marker-based workaround**: instead of introducing a separate calibration object, attach or fit markers to the instrument (e.g., a cylindrical marker fitted on the tool shaft), or use ArUco-style fiducial markers + an external camera for offline global optimization (see A Framework for Automated Dissection Along Tissue Boundary).
- **Marker-free / estimator route**: let the instrument and the robot themselves serve as the calibration object, and estimate online by fusing kinematics and image features with an [[Kalman Filter|EKF]] / AEKF / particle filter (see On-the-fly Hand-Eye Calibration for the dVRK). Accuracy is constrained by the quality of the initial calibration and feature detection.
- **Rendering / learning-based**: differentiable rendering, Gaussian Splatting, end-to-end pose estimation with reinforcement learning. Silhouette rendering tends to become inaccurate when initialization is poor or it gets trapped in a local minimum, and the rendering overhead often limits real-time performance.

## vs.

- **vs. [[Calibration]] (confidence calibration)** — same name, different thing; see the notice at the top of the page.
- **vs. kinematic calibration (encoders / DH parameters / potentiometers)** — the latter looks for the true values in **joint space**, the former aligns two coordinate frames in **Cartesian space**. Each is necessary for the other but not sufficient: with accurate encoders, inaccurate DH parameters will still make the tool deviate; with accurate hand-eye, inaccurate joint readings will still make the pose drift. There is a mathematical division-of-labor boundary — **a single static hand-eye can only absorb the bias error of the 1st potentiometer, not that of the 2nd** (the compensation transform for the latter depends on the first joint angle and is not constant), which is precisely the hard reason why "calibration must be done online".
- **vs. [[Position-Based Visual Servoing (PBVS)]]** — PBVS is a **use**, hand-eye is the **prerequisite** it depends on; the accuracy ceiling of PBVS is bounded by the absolute accuracy of pose estimation and of the calibration on this page.

## Related

- [[dVRK (da Vinci Research Kit)]]
- [[Potentiometer Calibration]] — the other half, in joint space: it determines which part of the bias can be absorbed by a static hand-eye
- [[Remote Center of Motion (RCM)]]
- [[Joint Compatibility Branch and Bound (JCBB)]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Kalman Filter]]
- [[Forward Kinematics]] · [[Inverse Kinematics]]
- [[Calibration]] — same name, different thing; be sure to distinguish them
- [[6-DoF Pose Estimation]]
- [[Zejian Cui]]

## Appears in

- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — self-built ArUco calibration + Helper frame: when the SUJ moves, only the helper↔base transform needs updating; the PSM directly records its pose relative to the ECM tip
- [[Sensory Glove-Based Surgical Robot User Interface]] — uses fiducial markers to directly calibrate $g_{rt}$ from PSM base → tip, removing the SUJ from the kinematic chain entirely
- [[Expanded CRCD]] — the dataset's kinematics inherit the self-built ArUco + Helper frame calibration from the previous work, not native dVRK output
SurgPose - Articulated Robotic Surgical Tool Pose Estimation — ⭐ explicitly **bypasses** the calibration route: regresses instrument pose directly from endoscopic images, because cable compliance and backlash prevent rigid-body kinematics from giving accurate localization
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation — the contrasting view: 2.56 mm with pure vision vs. a 1.86 mm ceiling for the calibration route, the same order of magnitude and without any calibration procedure
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] — builds a unified world frame with a checkerboard + hand-eye calibration to align the Zivid camera frame with the base frames of the UR10e / UR5 arms; the paper does not report calibration accuracy separately, and the 1.61 mm resection margin error already includes it
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — optical tracker + end-effector marker to solve ${}^{R}T_{G}\,{}^{G}T_{M} = {}^{R}T_{O}\,{}^{O}T_{M}$ (solving for marker→gripper and tracker→base simultaneously), then obtaining joint ground truth via IK; the same data serves both for hand-eye and for training
- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — an example of the rendering / learning-based route: differentiable silhouette rendering + shaft edge lines + gripper tip keypoints jointly optimize the 6D camera-to-robot transform, with multiple initial values scattered over a "look-at" hypothesis space to get around local minima; q1–q4 errors are absorbed in lumped form
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] — a fast single-frame route: a network detects shaft edges + keypoints and the pose is then solved geometrically, replacing PnP and differentiable rendering for instrument pose initialization; relies on joint readings to fix the rotation angle about the shaft
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — lumps everything before the first visible joint into ${}^{CAM}T_{PSM}$ and corrects it together with 4 joints; ⚠️ the optical tracking "ground truth" itself went through a pre-acquisition hand-eye calibration, and the authors acknowledge that the worse x-axis results are partly due to that bias
- [[Surgical Robot Transformer (SRT)]] — the counterargument: calibration requires ground truth at both collection and inference time, which does not apply to already-collected clinical data, so relative actions are used instead
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|KV-EndoNeRF]] — errors in the camera–endoscope extrinsics directly bias the scale

## Next

- [[Remote Center of Motion (RCM)]] — it is the physical constraint that the lumped transform ignores but that really exists; adding the 3D RCM position back as a pseudo-observation is the currently accepted direction for fixing this.
