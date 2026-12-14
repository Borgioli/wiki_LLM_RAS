---
type: concept
aliases: [Point Cloud, 3D Point Cloud]
domains: [Robotics, Surgery Robotics]
tags: [concept, perception, geometry]
updated: 2026-11-30
sources: 11
---
A **Point Cloud** is a set of discrete points in 3D space (each point may carry a color and a normal vector), usually obtained by back-projecting measurements from an RGB-D / depth camera (such as a RealSense). It is the most direct scene representation for geometric perception. It is intuitive and easy to manipulate but lacks topological structure, and it often requires downsampling (voxel grid filter) and normal estimation before registration or segmentation.

## Why It Matters
- It is the core input to [[Iterative Closest Point (ICP)]] registration and [[6-DoF Pose Estimation]], and thereby serves [[Grasp Synthesis]].
- Multi-camera point clouds are fused into a complete scene at Time 0, and background subtraction then yields the geometry of the object to be manipulated.
- Alongside mesh / voxel / SDF / NeRF, it is one of the 3D geometric representations, each with its own accuracy–memory trade-off.

## Why It Matters (continued)
- Instance segmentation masks can filter a scene point cloud down to the point cloud of a single object, linking the perception and manipulation pipelines.

## vs.

- **vs. mesh / voxel / SDF / NeRF**: the trade-off axis among the five 3D representations is **accuracy-memory-topology**. A point cloud is the most direct (native sensor output) but has **no topology** — it does not know which points belong to the same surface, so collision checking or volume computation cannot be done directly and reconstruction is required first. A mesh has topology but struggles to express uncertainty; an SDF makes inside/outside and distance queries easy; NeRF/[[4D Gaussian Splatting]] excel at novel view synthesis rather than geometric accuracy.
- **vs. depth map**: a depth map is a **2.5D grid in the camera's viewpoint**, which preserves pixel adjacency and can therefore be convolved directly; a point cloud is the back-projected 3D set, which discards the grid structure but gains the ability to be fused across multiple views. This is also why the PointNet family has to be specifically designed with permutation-invariant architectures.
- **vs. [[Instance Segmentation]]**: segmentation is an operation **on 2D images**, and its mask is used to filter the point cloud down to a single object — within the pipeline the two are upstream and downstream stages rather than substitutes.

## Related
- [[Iterative Closest Point (ICP)]]
- [[6-DoF Pose Estimation]]
- [[Instance Segmentation]]
- [[Octree]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Segment Anything (SAM)]]

## Appears in
- [[RM L07 - Geometric Perception and Depth Sensing]]
- [[RM L08 - Point Cloud Registration and ICP]]
- [[RM L06 - Grasp Selection and Force Closure]]
- [[World Action Models - A Survey]] (the geometric-primitive category of the predictive substrate Φ: point cloud / flow / depth)
- [[Expanded CRCD]] — ships with intrinsics and extrinsics, so reconstruction can be done directly; the point cloud produced by SGM is stored as a {(u,v)|(x,y,z)} dictionary, giving O(1) pixel→3D lookup
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] — the partial single-view point cloud from a Zivid 2+ M60 is the only conditioning input to the occupancy network; during training, a virtual camera + occlusion masks (suction tool, cut-off plane) are used to generate point clouds corresponding to 256 × 256 depth maps from simulated meshes, with viewpoints randomized within ±35°
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — Point Transformer V3 corrects cross-frame inconsistencies on the anchor point cloud
