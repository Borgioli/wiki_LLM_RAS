---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_07_geo_perception1_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, perception]
updated: 2026-06-08
---

## TL;DR

Geometric perception (Part 1): turn off the "perception Oracle/cheat port" of the previous lectures and use real depth cameras to perceive object poses. This lecture covers the technical principles of several types of depth sensing and multiple representations of 3D geometry, and puts forward the core viewpoint: **pose estimation is essentially an inverse kinematics problem**, which has a closed-form SVD solution when the correspondences are known (leading into ICP in the next lecture).

## Key Contributions / Claims

- **Taxonomy of depth sensing technologies**: Lidar (time of flight, long range but bulky); stereo vision (depth from disparity $d=fB/\text{disparity}$, fails on low texture); structured light (projects a pattern, first-generation Kinect); projected texture stereo (RealSense D415, multiple cameras do not interfere with each other, blind zone 0.3m); monocular depth (deep learning, no absolute scale).
- **The shift of era in depth vs. RGB**: a few years ago, if forced to "pick one of the two", one would have kept depth; now one would without question keep RGB, since the color semantic features extracted by deep learning are stronger; geometric methods led in the 2019 BOP, and deep learning caught up in 2020.
- **3D representations and conversions**: depth image / [[Point Cloud|point cloud]] / triangle mesh / voxels / SDF / NeRF, each with its own strengths and weaknesses, and interconvertible; converting depth image → point cloud loses the "ray is unobstructed" information (free-space constraint), so do not discard the raw depth image lightly.
- **Pinhole camera model**: the intrinsics $K$ (focal length/principal point) perform the projection, and the inverse projection is $[X^C;Y^C;Z^C]=Z^C K^{-1}[u;v;1]$; the extrinsics ${}^WX^C$ (calibration or wrist forward kinematics) move camera points into the world frame.
- **Pose estimation = inverse kinematics**: given model points + scene points + extrinsics, solve for ${}^WX^O$, which is isomorphic to IK. Why solve the full IK directly this time rather than differential IK? Perception has no "current state" to linearize about, so the first frame must be solved nonlinearly; moreover, the kinematic chain in registration is extremely short (a single rigid transform), so SVD is feasible.
- **Closed-form SVD solution to the Wahba problem**: centroid alignment decouples rotation/translation → data matrix $W=\sum(p^{s_i}-\bar p^s)({}^Op^{m_{c_i}}-{}^O\bar p^m)^T$, $W=U\Sigma V^T$, $R^*=UDV^T$ ($D=\mathrm{diag}(1,1,\det UV^T)$ prevents an improper rotation), $p^*=\bar p^s-R^*{}^O\bar p^m$.

## Involves

- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Point Cloud]] · [[6-DoF Pose Estimation]] · [[Iterative Closest Point (ICP)]] · [[Inverse Kinematics]] · [[Robot Manipulation]]

## Related sources

- Previous lecture: [[RM L06 - Grasp Selection and Force Closure]] · Next lecture: [[RM L08 - Point Cloud Registration and ICP]]
- Same topic: [[RM L16 - Deep Perception and Object Segmentation]] · [[RM L17 - Deep Perception and Pose Estimation]] (deep learning perception)

> For details, see the original text: `source_path`.
