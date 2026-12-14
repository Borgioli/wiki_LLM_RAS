---
type: concept
aliases: [Soft Robotics]
domains: [Robotics]
tags: [concept, hardware, contact]
updated: 2026-08-03
sources: 1
---
**Soft Robotics** refers to robots whose bodies are made of compliant, deformable materials (such as pneumatic soft hands, jamming grippers, and suction grippers). Their deformation turns the point contact of rigid bodies into conforming surface contact and stores energy in the structure, giving them a natural advantage in safe interaction and in handling fragile objects.

## Why It Matters
- A compliant body is safe and forgiving, well suited to contact-rich tasks such as handling fragile objects, unscrewing caps, and stacking.
- The shift from point contact to surface contact changes how [[Contact Mechanics]] and grasping are modeled.
- Soft structures naturally support the richest tactile modalities and, together with [[Tactile Sensing]], are mutual extensions of proprioception; the price is that modeling/simulation requires finite elements, and control is harder.

## vs.

- **vs. [[Compliance]]**: **this page is the hardware route, while that page is the behavioral property.** A soft robot is the extreme case of "building compliance into the material"; but compliance can also come from the springs of a [[Series Elastic Actuator (SEA)]], or be produced purely by an impedance controller. Conversely, a soft body remains compliant even when powered off -- this inability to be switched off is both a safety advantage and a control difficulty.
- **vs. rigid robots**: it is not just "softer" -- point contact becomes **conforming surface contact**, which fundamentally changes how [[Contact Mechanics]] is modeled (the rigid-body analysis based on friction cones no longer applies directly) and also forces simulation to use finite elements rather than rigid-body dynamics. Precision and modeling difficulty are the price.
- **vs. [[Tactile Sensing]]**: mutual extensions of proprioception -- soft structures naturally support the richest tactile modalities (the deformation itself is the signal). But the two are independent: a soft gripper can have no sensors at all, and a rigid arm can be covered in GelSight.

## Related
- [[Tactile Sensing]]
- [[Contact Mechanics]]
- [[Grasp Synthesis]]

## Appears in
- [[RM L23 - Soft Robotics and Tactile Sensing]]
