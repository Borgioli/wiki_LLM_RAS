---
type: entity
category: system
aliases:
  - Intel RealSense D435i
  - RealSense D435i
domains:
  - Projects
tags: []
updated: 2026-06-04
sources: 1
---

An RGB-D depth camera made by Intel with a built-in IMU. It views the chessboard from above and provides aligned color images and depth maps, forming the hardware basis of the project's visual perception.

## Key facts

- **Stereo infrared + RGB**: depth range of 0.1–10 m, with the depth map pixel-aligned to the color image, which makes back-projection from 2D detections to 3D coordinates convenient.
- Built-in **IMU (accelerometer + gyroscope)** that supports visual-inertial odometry (VIO), though the project mainly uses the RGB-D functionality.
- Driven through the `librealsense2` SDK, with an official [[ROS2]] node (`realsense2_camera`) that directly publishes topics such as `/color/image_raw` and `/depth/image_rect_raw`.
- [[YOLOv8]] performs piece detection on the RGB image, the depth map supplies the Z value, and these are combined with the camera intrinsics to compute each piece's 3D position in the robot base frame.
- Mounted in a fixed top-down position (eye-to-hand); requires **hand-eye calibration** (eye-to-hand calibration) with the [[xArm 6]] to align the camera and robot coordinate frames.

## Related

- [[YOLOv8]]
- [[ROS2]]
- [[MoveIt2]]
- [[xArm 6]]
- [[Robot Manipulation]]
- [[Pick and Place]]

## Appears in

- [[Boardgame Robot Arm Plan]]
