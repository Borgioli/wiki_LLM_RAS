---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_23_soft_tactile_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
The final lecture of the course: soft manipulation and tactile sensing. Tedrake critically examines the three advantages of soft robots that are commonly cited, pointing out that the real source of geometric robustness is **point contact → surface contact** (diversity of normal vectors) rather than springs as such; intrinsic safety holds at initial contact, but pneumatic energy storage can become a hazard. The tactile sensing portion follows GelSight visuotactile sensing as its main thread, "treating the finger as another depth camera", and closes by using whole-body tactile skin to re-examine the collision-free planning paradigm built on a "fear of contact".

## Key Contributions / Claims
- **Critique of the advantages of softness**: intrinsic safety ($J_{soft}\to0$ as $m_{skin}\to0$, holds only at initial contact), geometric robustness (truly arising from the diversity of normal vectors in surface contact $\mathbf{f}=\int\mu p\,\hat n\,dA$), low cost and durability; softness in turn lowers the upper limit on achievable stiffness/bandwidth.
- **Proximity principle of contact sensing**: sensors should be as close to the contact point as possible; intermediate mass introduces dynamic lag that attenuates high-frequency force signals. Prefer a proximal sensor with low accuracy over a distal one with high accuracy.
- **Classification of tactile information**: in order of increasing complexity: binary contact → normal force → shear force → temperature → material → texture → contact geometry (visuotactile, very high); geometric information is often more important than force information (buttoning a button is an alignment problem).
- **Multi-cell architecture of human touch**: Meissner/Merkel/Pacinian/Ruffini handle low frequency, static pressure, high-frequency vibration, and skin stretch respectively; this is the engineer's ultimate goal.
- **GelSight**: transparent gel + rear-mounted camera + photometric stereo to reconstruct contact geometry (10–40 microns, able to read the text on a banknote); dot-array tracking to measure shear force; evolution through the DIGIT/GelSlim/Svelte series.
- **GelSight three-step value chain**: geometry reconstruction → fusion with external cameras for pose tracking → use as an additional observation for diffusion policies; whole-body tactile skin can relax the collision-free planning assumption.

## Involves
- Entities: [[Russ Tedrake]] · [[Toyota Research Institute]] · [[MIT]] · [[Drake]]
- Concepts: [[Tactile Sensing]] · [[Contact Mechanics]] · [[Soft Robotics]] (red link) · [[Diffusion Policy]] · [[Force Control]]

## Related sources
- Previous lecture: [[RM L22 - Foundation Models and LLM Planning]] (this is the final lecture of the course)
- Force control foundations: [[RM L14 - Force Control]] · Contact simulation: [[RM L09 - Contact Simulation and Spatial Forces]] · Learned control: [[RM L18 - Visuomotor Policies and Behavior Cloning]]

> For details, see the original: `source_path`.
