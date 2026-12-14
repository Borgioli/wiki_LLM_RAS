---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_16_deep_perception1_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Deep Perception (Part 1): why manipulation needs to move from geometric perception to deep learning: geometric methods lack semantics and fail under occlusion or with transparent materials. The lecture systematically reviews the hierarchy of computer vision tasks (classification → detection → semantic segmentation → instance segmentation → pose estimation), with instance segmentation being the basic requirement for manipulation perception (segmentation mask → isolated point cloud → ICP or antipodal grasping). It covers CNN fundamentals, detection/segmentation architectures, training data generation and sim-to-real, and then the CLIP/SAM foundation models.

## Key Contributions / Claims
- **Task hierarchy**: image classification (ImageNet, 14 million images) → object detection (bounding boxes) → semantic segmentation (per-pixel class) → instance segmentation (per-instance mask, COCO 80 classes); instance segmentation plugs directly into the manipulation pipeline.
- **CNN fundamentals**: convolution encodes translation equivariance and shares weights; downsampling → growing receptive field forms a feature pyramid (FPN); FCN/U-Net use transposed convolutions for dense prediction.
- **Evolution of detection**: sliding window → R-CNN (selective search) → Fast/Faster R-CNN (feature sharing + RPN) → YOLO (single-shot regression, IoU/NMS).
- **Instance segmentation**: Mask R-CNN = Faster R-CNN + mask branch (FCN) + ROIAlign bilinear interpolation; hands-on tests with torchvision show that ten epochs + COCO pretraining are enough to segment YCB objects.
- **Transfer learning**: the "surprising discovery": early network layers learn generic primitives while the last layers encode categories, so swapping the detection head + fine-tuning on a small amount of data cuts data requirements by two to three orders of magnitude.
- **Training data**: human crowdsourcing, LabelFusion (three clicks + ICP back-projection for automatic annotation), Drake simulation label_image (free annotation).
- **Sim-to-Real**: high-fidelity rendering vs **domain randomization** (making the training distribution extremely broad, $P_{train}\supset P_{real}$).
- **Foundation models**: CLIP (400 million image-text pairs, zero-shot open vocabulary), SAM (promptable segmentation, SA-1B with 1 billion masks, also works well on robot data, Grounded-SAM for text-driven use); fine-tuning is being replaced by prompt engineering.

## Involves
- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Foundation Model]] · [[Iterative Closest Point (ICP)]] · [[6-DoF Pose Estimation]] · [[Instance Segmentation]]

## Related sources
- Previous lecture [[RM L15 - Arm Control and Inverse Dynamics]] · Next lecture [[RM L17 - Deep Perception and Pose Estimation]]
- Geometric perception/ICP prerequisites: [[RM L07 - Geometric Perception and Depth Sensing]] · [[RM L08 - Point Cloud Registration and ICP]]

> For details, see the original: `source_path`.
