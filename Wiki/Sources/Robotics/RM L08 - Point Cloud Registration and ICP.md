---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_08_geo_perception2_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation, perception]
updated: 2026-06-08
---

## TL;DR

Geometric perception (Part 2): moving from ideal laboratory point clouds to real-world "messy" point clouds. The previous lecture gave a closed-form SVD solution under known correspondences, but in reality correspondences are unknown, noise is non-Gaussian, views are partial, and the outlier ratio often reaches 90%. This lecture systematically covers [[Iterative Closest Point (ICP)]] and its family of robustified variants: soft correspondences (CPD), robust losses, additional physical constraints, global registration (RANSAC), and certifiable optimality (TEASER++).

## Key contributions / claims

- **ICP = alternating optimization**: fix correspondences → solve for the pose with SVD; fix the pose → find correspondences by nearest neighbor. It decreases monotonically and is guaranteed to converge, but easily falls into local minima (positive feedback from wrong correspondences, symmetry, non-Gaussian noise). kd-tree/FLANN accelerate nearest-neighbor search.
- **The messiness of real point clouds**: depth noise depends on normal direction/material/blind spots and appears as "blocky noise"; views are partial (back/bottom faces invisible); outliers (spurious sensor returns + scene clutter, at extremely high ratios). Under the standard squared loss, two or three outliers are enough to skew the pose.
- **General correspondence-matrix framework** $C_{ij}\in\{0,1\}$ (outlier = an entire row of zeros), which handles outliers/occlusion/partial views in a unified way.
- **Soft correspondence = CPD** (Myronenko & Song 2010): $C_{ij}\in[0,1]$ is given by the Gaussian mixture posterior, and the weights of distant points → 0 to suppress outliers, at a cost of $O(N^2)$; **FilterReg** (Gao & Tedrake 2019) models the scene points as spatial Gaussians, bringing the cost back down to $O(N_s)$.
- **Robust losses**: truncated least squares TLS (an outlier's contribution is fixed at $c^2$ with zero gradient, equivalent to maximizing the number of inliers); a precomputed SDF reduces distance queries to $O(1)$; DART uses an SDF + non-penetration + free-space constraints to track articulated bodies in real time.
- **Non-correspondence physical constraints**: non-penetration ($\phi_{table}\ge0$), static equilibrium, free space (camera ray segments must be empty, which can be constructed as virtual obstacles): physical priors that a pure correspondence objective cannot express.
- **Global registration**: RANSAC (no initial guess needed, number of iterations $T\ge\log(1-p)/\log(1-(1-\epsilon)^k)$) + FPFH/SHOT/PPF features; maximum-clique outlier pruning (distance invariants); **TEASER++** (Yang 2020) decouples scale → translation → rotation + SDP relaxation for rotation, and **can certify global optimality a posteriori**.
- Practice: a coarse initial guess from deep learning + ICP refinement is the current BOP best practice; LabelFusion uses ICP to automatically generate training labels.

## Involves

- Entities: [[Russ Tedrake]] · [[Drake]]
- Concepts: [[Iterative Closest Point (ICP)]] · [[Point Cloud]] · [[6-DoF Pose Estimation]] · [[Semidefinite Programming (SDP)]] · [[Sums-of-Squares Optimization]] · [[Robot Manipulation]]

## Related sources

- Previous lecture: [[RM L07 - Geometric Perception and Depth Sensing]] · Next lecture: [[RM L09 - Contact Simulation and Spatial Forces]]
- Same topic: [[RM L17 - Deep Perception and Pose Estimation]] (deep-learning 6D pose)

> For details, see the original: `source_path`.
