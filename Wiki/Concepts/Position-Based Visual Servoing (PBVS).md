---
type: concept
aliases: [Position-Based Visual Servoing, PBVS]
domains: [Surgery Robotics, Robotics]
tags: [concept, visual-servoing, control, autonomous-surgery, perception]
updated: 2026-08-03
sources: 5
---
**Position-Based Visual Servoing (PBVS)** is a servoing approach that first reconstructs vision into a **3D Cartesian pose** and then closes the loop in Cartesian space: perception is responsible for outputting "where the target is (in 3D)", and the controller is responsible for driving the end-effector error to zero in Cartesian space. The error is measured in millimeters/angles, not pixels.

## Why It Matters

[[Kihwan Oh]]'s autonomous gallbladder dissection V1 is a clean example: segmentation → point cloud reconstruction of the 3D dissection boundary → downsampling into waypoints → the hook cautery advances along this **precomputed waypoint trajectory** using PBVS. The result was 11 trials, a weighted mean error of **~0.3 mm**, and a duration of ~2 minutes.

**What happens without it**: neither of the other two routes works. (1) Pure kinematic open loop: the passive potentiometers in the SUJ of the [[dVRK (da Vinci Research Kit)]] introduce **cm-level** translation error. Humans compensate in real time using vision, but closed-loop autonomy has no such source of compensation, so open-loop execution is bound to drift off and collide. (2) Writing the controller in image space: the error cannot be interpreted at tissue scale, and it is also hard to solve jointly with [[Inverse Kinematics|IK]], workspace and instrument limits. PBVS decouples "seeing" and "controlling" into two separately measurable modules, which is what makes a metric such as "0.3 mm", one that a surgeon can understand, valid.

**Its failure modes are equally clear**: the accuracy ceiling of the whole chain is bounded by the **absolute accuracy of pose estimation and [[Calibration|calibration]]**. V1 exposed four issues: perception failure when tissue color goes OOD after electrocautery, motion jitter caused by dropped keypoints at the image edges, the inability of a single arm to stabilize tissue during energy delivery, and a workspace limited by the fixed endoscope. The first two are both cases of "the intermediate quantity, the 3D pose, was computed wrong, yet the controller trusted it completely". The V2 fix was not to replace PBVS but to **replace offline waypoints with a boundary re-extracted online** and add forceps traction, which cut ~100 s down to **~30 s** with an RMSE of ~0.5 mm.

## Variants / Lineage

- **Offline-waypoint PBVS (V1)** → **online-target PBVS (V2)**: each iteration reselects the target from the updated tissue state, combined with a local surface coordinate frame (skeleton / dissection boundary / inward normal obtained via PCA) so that both instruments share a consistent alignment.
- Lineage of pose sources: stereo reconstruction + [[Point Cloud|point cloud]] → keypoint regression → end-to-end [[6-DoF Pose Estimation]]. Kihwan's ViT chapter goes to the last stage: stereo cross-attention directly regresses the 3D tip translation and **consumes no camera calibration parameters**.

## vs.

- **vs. IBVS (Image-Based Visual Servoing)**: the other half of the same family. IBVS defines the error on the **image plane** (pixel differences of feature points) and requires neither explicit 3D reconstruction nor precise calibration; it is robust to depth error, but the shape of the Cartesian trajectory is not controllable. PBVS is the opposite: the Cartesian trajectory is intuitive, can be constrained and can be reported in millimeter metrics, at the cost of sensitivity to reconstruction and calibration. The very fact that V1 reported 0.3 mm is something that can only be stated under PBVS.
- **vs. pure kinematic position control**: the feedback quantity in PBVS comes from the **camera** rather than the joint encoders, so it can absorb the cm-level systematic error of the SUJ. Conversely, when the camera cannot see (occlusion, smoke, color drift), it degenerates into open loop.
- **vs. [[Inverse Kinematics]]**: IK is the inner loop that "solves for joint angles given a Cartesian target"; PBVS is the outer loop that **produces** this Cartesian target. The two are connected in series, and the online IK in Kihwan's system is solved with SLSQP.
- **vs. end-to-end visuomotor policies ([[Imitation Learning]] / [[Vision-Language-Action Model (VLA)]])**: PBVS has an explicit intermediate representation (the 3D pose) that can be inspected and whose error can be reported. End-to-end policies do not; when something goes wrong they can only be retrained as a whole, but they are also not constrained by the bottleneck that "pose estimation must be computed correctly first".

## Related

- [[dVRK (da Vinci Research Kit)]] · [[Kihwan Oh]] · [[CRCD Dataset]]
- [[Inverse Kinematics]] · [[Calibration]] · [[6-DoF Pose Estimation]] · [[Point Cloud]]
- [[Instance Segmentation]] · [[Surgical Tool Detection]] · [[Segment Anything (SAM)]]
- [[Teleoperation]] · [[Imitation Learning]]
- [[Forward Kinematics]]
- [[Hand-Eye Calibration]]
- [[Remote Center of Motion (RCM)]]
- [[University of Illinois Chicago (UIC)]]

## Appears in

- [[Kihwan Defence (Source Card)]]
- [[Surgical Robot Transformer (SRT)]]: the camera-centric baseline is a PBVS-style absolute pose action, which achieved 0 success on all three tasks on the dVRK
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantically coupled autonomous laparoscope control]]: laparoscope control that takes the centroid of the active entities as the field-of-view target
