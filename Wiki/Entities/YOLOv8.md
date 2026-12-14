---
type: entity
category: system
aliases:
  - YOLOv8
domains:
  - Projects
tags: []
updated: 2026-09-01
sources: 4
---

A real-time object detection model from Ultralytics (the eighth generation of the YOLO series), and the project's starting solution for visual perception, used to recognize 12 classes of chess pieces and localize their board coordinates.

## Key facts

- Built on a **CSP-Darknet + PAFPN + Decoupled Head** architecture, it is a single-stage detector whose inference speed can reach several hundred frames per second on a GPU.
- Training task in the project: recognize 12 classes of chess pieces (6 types each for white and black) and compute the 3D world coordinates of the pieces using depth information from the [[Intel RealSense D435i]].
- The detection results (bounding box + class) are converted into a **FEN string** and passed to [[Stockfish]] or [[OpenSpiel]] for game position analysis.
- The 3D coordinates are published over [[ROS2]] topics, and [[MoveIt2]] plans the grasping trajectory of the [[xArm 6]].
- Synthetic images rendered by [[Isaac Sim]] can be used for data augmentation to alleviate the shortage of real chess piece images ([[Domain Randomization]]).

## Related

- [[Intel RealSense D435i]]
- [[Stockfish]]
- [[OpenSpiel]]
- [[ROS2]]
- [[MoveIt2]]
- [[xArm 6]]
- [[Isaac Sim]]
- [[Domain Randomization]]
- [[Segment Anything (SAM)]]

## Appears in

- [[Boardgame Robot Arm Plan]]
SurgPose - Articulated Robotic Surgical Tool Pose Estimation -- one of the three baselines (mAP 63.3 / 16.4 ms), the balance point between accuracy and latency
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantically Coupled Autonomous Laparoscope Holding]] -- instrument / object detection front end
