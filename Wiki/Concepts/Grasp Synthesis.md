---
type: concept
aliases: [Grasp Synthesis, Grasp Selection, Force Closure, Form Closure]
domains: [Robotics]
tags: [concept, manipulation, grasping]
updated: 2026-08-03
sources: 3
---
**Grasp Synthesis** studies "where to place the fingers on an object, and how much force to apply, in order to hold it firmly". Classical theory analyzes **form closure** and **force closure** based on a known object model; the core contribution of this course is to extend these insights to **point clouds of unknown objects**: as long as normals can be estimated, one can search for approximately antipodal grasp point pairs.

## Why It Matters
- **Form Closure**: under purely geometric constraints the object cannot move in any direction (it is "caged"); this is the strongest condition but extremely difficult to achieve with a two-finger gripper.
- **Force Closure**: once friction is considered, the contact forces can balance **any** external wrench. Criterion: the **Minkowski sum** of the **contact wrench cones** at the contact points (the Coulomb friction cone extended to 6 dimensions) covers the whole of $\mathbb{R}^6$.
- **Antipodal grasp heuristic**: when the normals at the two contact points are collinear and opposite, the Minkowski sum of the friction cones in the translational directions naturally covers all directions; this turns "model-driven" grasp planning into "data-driven" planning: find antipodal point pairs from point cloud normals (least-squares plane fitting, eigenvector of the covariance matrix with the smallest eigenvalue).
- **Grasp quality metric**: the radius of the largest inscribed ball inside the convex hull of the contact wrench cones, which quantifies the disturbance rejection margin.

## Variants / Lineage
- **Geometric heuristics**: normal-aligned sampling / ray casting to find antipodal point pairs + scoring (antipodal term + direction preference + hard collision constraints).
- **Learning-based grasping**: **GPD** (ten Pas 2017, detecting grasp poses in point clouds), **Dex-Net / GQ-CNN** (Mahler 2017, training a CNN with simulated grasp quality metrics as labels to bridge sim-to-real), **GraspNet-1Billion** (end-to-end point cloud grasping).
- Geometric methods are limited under partial occlusion, with transparent objects, or when the center of mass is uncertain (e.g. a hammer); learning-based methods make up for this.

## vs.

- **vs. [[Contact Mechanics]]**: this page is an application of it to **static stability criteria**: the force closure criterion is that the Minkowski sum of the wrench cones at the contact points (the Coulomb friction cone generalized to 6 dimensions) covers $\mathbb{R}^6$. The friction cone comes from contact mechanics and is not a product of this page.
- **vs. [[Force Control]]**: grasp synthesis asks "where to put the fingers" (offline, geometric), while force control asks "how to regulate the forces once they are placed" (online, dynamic). The two are in series: the former provides the contact configuration, and the latter maintains stability in that configuration.
- **vs. learning-based grasping (GPD / Dex-Net / GraspNet)**: geometric methods are limited under **partial occlusion, with transparent objects, or when the center of mass is uncertain** (e.g. a hammer), because they depend on reliable normal estimation and a known mass distribution. Learning-based methods get around these by using simulated grasp quality metrics as labels, at the cost of losing an interpretable stability certificate. **This trade-off has the same shape as the "model-driven vs. data-driven" divide across all of robotics.**
- **vs. [[Pick and Place]]**: grasp synthesis solves only the "pick" step; pick and place also includes approach, transport, placement, and overall motion planning.

## Related
- [[Contact Mechanics]]
- [[Pick and Place]]
- [[Affordance]]
- [[Ken Goldberg]]
- [[6-DoF Pose Estimation]]
- [[Dexterous Manipulation]]: multi-fingered dexterous grasping / in-hand manipulation scenarios

## Appears in
- [[RM L06 - Grasp Selection and Force Closure]]
- [[RM L17 - Deep Perception and Pose Estimation]]
