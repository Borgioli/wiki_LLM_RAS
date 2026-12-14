---
type: concept
aliases: [Octree, OctoMap]
domains: [Robotics]
tags: [concept, perception, mapping]
updated: 2026-08-03
sources: 1
---
**Octree** is a hierarchical space-partitioning data structure for 3D space in which each internal node divides a cube evenly into 8 sub-cubes (branching factor = 8), saving a large amount of memory through a multi-resolution hierarchical representation. **OctoMap** (Hornung et al., 2013), which is built on it, incrementally updates occupancy probabilities in log-odds form, turning raw point clouds directly into an efficient probabilistic 3D occupancy map.

## Why It Matters
- The multi-resolution property allows one and the same data structure to meet the precision requirements of both navigation (10–30 cm) and manipulation (1–5 cm).
- When the environment is unknown and background subtraction is not possible, OctoMap provides a model-free representation of collision geometry, which can be approximated with spheres to speed up collision checking.
- It is the standard environment representation for integration with [[SLAM]] in mobile manipulation.

## vs.

- **vs. uniform voxel grid**: An octree is **multi-resolution** -- open regions are represented by a single node as a large cube, and subdivision occurs only near object surfaces. At the same precision, the memory footprint differs by several orders of magnitude, which is also why it can meet the precision requirements of both navigation (10–30 cm) and manipulation (1–5 cm).
- **vs. [[Point Cloud]]**: A point cloud is the **raw form of the measurements** (no topology, no free-space information); OctoMap converts it into a **probabilistic occupancy map** that explicitly distinguishes between "known occupied / known free / unknown". This three-state distinction is essential for planning -- "no points" in a point cloud may mean either that the space is empty or that it was not measured.
- **vs. SDF / [[4D Gaussian Splatting]]**: An SDF gives a continuous distance field (convenient for gradient-based collision avoidance), while Gaussian splatting excels at rendering. The octree is positioned as a **discrete approximation of collision geometry** -- less precise than an SDF, but cheap to update incrementally and naturally suited to the sensor's ray-casting model.

## Related
- [[SLAM]]
- [[Point Cloud]]

## Appears in
- [[RM L13 - Mobile Manipulation]]
