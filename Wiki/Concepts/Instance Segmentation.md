---
type: concept
aliases: [Instance Segmentation, Mask R-CNN]
domains: [Robotics]
tags: [concept, perception, deep-learning]
updated: 2026-09-01
sources: 10
---
**Instance Segmentation** separates **every object instance** in an image individually at the pixel level (different individuals of the same class are also distinguished from one another). The representative architecture, **Mask R-CNN** (He et al., 2017), adds a mask branch to Faster R-CNN, with three outputs (class / bounding box / mask), and uses ROIAlign bilinear interpolation to eliminate quantization error. It remained SOTA for a long time (until foundation models such as SAM appeared).

## Why it matters
- A key step before manipulation: use the mask to filter the scene [[Point Cloud]] down to the point cloud of a single object, linking perception and grasping.
- A COCO-pretrained Mask R-CNN can be fine-tuned to robotic/industrial scenes, with domain data often generated using [[Drake]] simulation or LabelFusion.
- Reliable object separation significantly strengthens the entire manipulation pipeline (detection → segmentation → pose → grasping).

## vs.

- **vs. Semantic Segmentation**: semantic segmentation labels only the **class** (these pixels are "cup"), whereas instance segmentation must also distinguish **individuals** (this is cup 1, that is cup 2). Robotic manipulation requires the latter: what you want to grasp is one particular cup, not the union of all cup pixels.
- **vs. object detection (boxes)**: when objects are elongated or occlude one another, boxes carry almost no information (overlap is extremely high); only masks can cleanly filter the [[Point Cloud]] into single objects. This is also why surgical scenes (instruments that are elongated and often occluded) depend more on segmentation than general scenes do.
- **vs. [[Point Cloud]]**: segmentation is an operation on **2D images**, while point clouds are **3D**. The two are chained in the pipeline: mask → filter point cloud → pose estimation → [[Grasp Synthesis]]. Performing segmentation directly on the point cloud (3D segmentation) is another route, at the cost of losing the benefits of 2D pretrained models.
- **vs. the SAM family of foundation models**: Mask R-CNN was SOTA for a long time, until promptable segmentation foundation models appeared. The trade-off became **high accuracy from domain fine-tuning** vs. **high zero-shot coverage**; industrial and surgical scenes still mostly use the former today.

## Related
- [[Point Cloud]]
- [[6-DoF Pose Estimation]]
- [[Grasp Synthesis]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Segment Anything (SAM)]]

## Appears in
- [[RM L16 - Deep Perception and Object Segmentation]]
- [[Autonomous Dissection in Robotic Cholecystectomy]]: adds a `liver bed` class to bring "appearance changes caused by the robot's own actions" into the training distribution; YOLO11l-seg achieves AP > 93 on all three classes, whereas DT2-seg / MaskDINO struggle to distinguish liver from liver bed
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]: Track-Anything semi-automatically expands the annotations to 50,149 images (≈35×), raising pig liver AP from 16.0 → 51.9 and pig gallbladder from 10.7 → 49.4; ⭐ the gain comes from the **distribution** (tissue being retracted, electrocauterized, and discolored) rather than the quantity
- [[Expanded CRCD]]: on the same data and test set, MaskDINO pushes pig liver AP(Seg.) from Detectron2's 68.4 to 90.0
SurgPose - Articulated Robotic Surgical Tool Pose Estimation: comes with part-level segmentation masks; SAM2 is used to convert fluorescent points into semantic keypoints
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation: segmentation masks are generated automatically by projecting the calibrated 3D model, not annotated manually
