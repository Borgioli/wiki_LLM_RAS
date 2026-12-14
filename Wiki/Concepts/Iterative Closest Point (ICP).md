---
type: concept
aliases: [Iterative Closest Point, ICP, Point Cloud Registration, Pose Estimation, CPD]
domains: [Robotics, Surgery Robotics]
tags: [concept, manipulation, perception, registration]
updated: 2026-09-20
sources: 5
---
**Iterative Closest Point (ICP)** is the core algorithm of geometric pose estimation: given an object model point cloud and a scene point cloud, find the rigid transformation $X\in\mathrm{SE}(3)$ when the correspondences are unknown. The idea is to alternate iteratively (fix the pose and determine correspondences by nearest neighbor, then fix the correspondences and update the pose in closed form via **SVD**) until convergence.

## Why It Matters
- With a good initial guess it has elegant finite-step convergence, and it is the baseline and refinement tool for point cloud registration / 6-DoF pose estimation.
- **Fundamental flaw**: wrong correspondences trap it in a local minimum that it cannot escape on its own; the non-Gaussian noise, **partial views**, and up to 90% **outliers** of real point clouds pull the standard quadratic-loss objective off course.
- The directions of improvement form a complete lineage: a generalized **correspondence matrix** $C_{ij}$ to handle outliers/occlusion in a unified way → **soft correspondences** → **robust losses** → additional physical constraints → global registration.

## Variants / Lineage
- **CPD (Coherent Point Drift)**: soft correspondences $C_{ij}\in[0,1]$ weighted by a Gaussian kernel (probabilistic GMM interpretation), suppressing outliers but at $O(N^2)$; **FilterReg** (Gao & Tedrake 2019) brings this back down to $O(N_s)$.
- **Robust losses**: truncated least squares (TLS) makes each outlier contribute a fixed constant with zero gradient, which is equivalent to maximizing the number of inliers.
- **Non-penetration / free-space constraints**: adding physical priors (DART real-time articulated body tracking relies on exactly these two).
- **Global registration**: RANSAC (+ FPFH/SHOT features), maximum-clique outlier pruning, **TEASER++** (SDP relaxation + a posteriori certifiable global optimality).

## vs.
- Relationship to [[6-DoF Pose Estimation]]: ICP is the refinement engine of geometric methods; modern best practice often uses deep learning to provide the initial guess and ICP to refine on the depth channel.

## Related
- [[6-DoF Pose Estimation]]
- [[Robot Manipulation]]
- [[Sums-of-Squares Optimization]]

## Appears in
- [[RM L07 - Geometric Perception and Depth Sensing]]
- [[RM L08 - Point Cloud Registration and ICP]]
- [[RM L16 - Deep Perception and Object Segmentation]]
- [[RM L17 - Deep Perception and Pose Estimation]]
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] -- as baselines for tumor localization in the CSI stage, ICP / CPD / V2S all lost to the occupancy network (centroid error 6.70 / 4.61 / 5.57 vs 3.08 mm); the failure mode is very typical: the kidney surface is smooth and nearly ellipsoidal, and the tumor is only a small bump of a few points in the point cloud, so the registration objective is under-constrained and the model "slides" along the organ surface; moreover, all three require manual initial alignment
