---
type: concept
aliases:
  - Harmonic Reducer
  - Harmonic Transmission
  - Harmonic Drive
  - Strain Wave Gearing
domains:
  - Robotics
tags:
  - concept
  - hardware
  - transmission
  - humanoid
  - supply-chain
updated: 2026-07-27
sources: 2
---

# Strain-Wave Reducer

**Strain-wave reducer (often called Harmonic Drive after the brand name)**: a transmission that achieves a large reduction ratio using a gear **deliberately made flexible**. Unlike ordinary gears, where all teeth mesh in the same way at once, only a small segment of teeth is engaged at any given moment, and the engagement zone propagates around the circumference like a wave, hence the name "strain wave". This structure achieves both extremely high precision and near-zero backlash in a very small volume.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: a motor spins fast but is inherently weak, and can barely lift anything if the load is attached directly to it; a reducer trades speed for torque (like the low gear on a mountain bike). Robot joints additionally require **extremely small backlash**: even a little play inside makes the arm feel loose and jittery. The strain-wave reducer has long been irreplaceable in the combination of "high reduction ratio + near-zero backlash + compactness", so it has become the default choice for humanoid joints where positioning accuracy matters, such as the shoulder, elbow, forearm, and wrist, and it is also a common part in semiconductor equipment, [[Surgery Robotics|surgical robots]], solar tracking, and aerospace components.
- **What would happen if it disappeared** (counterfactual): the benchmark for strength-to-weight ratio in compact joints would vanish, and humanoid upper limbs would either have to become thicker and heavier (switching to cycloidal/multi-stage planetary) or give up positioning accuracy and move to the [[Quasi-Direct Drive|QDD]] + software compensation route. At the same time, the cost structure of the whole-robot BOM would be redrawn: in current designs it is often **the most expensive single part in the entire body**, frequently costing more than the motor and sensors combined.

## Prerequisites

- [[Manipulator Equations]] → [[Force Control]] → (this concept)

## Variants / Lineage

The three main lines of joint reduction solutions (essentially all of them can be seen on humanoids):

| Type | Principle | Typical position on a humanoid | Characteristics |
|---|---|---|---|
| **Harmonic / strain wave** (this concept) | Flexible gear, engagement zone propagates like a wave | Shoulder, elbow, forearm, wrist | Reduction ratio 50:1–100:1; near-zero backlash, best strength-to-weight ratio; relatively low efficiency, vulnerable to shock, repeated deformation of the flexible part causes wear; essentially not backdrivable |
| **Cycloidal / RV** | Thick lobes pushing rollers/pins replace involute teeth, an eccentric input shaft drives the disc in a wobbling motion | Waist, hip, knee | Large contact area, high shock resistance (an industrial arm can survive hitting a wall); small backlash, high stiffness; precision rolling elements make assembly expensive, and balancing the wobbling disc usually requires adding a redundant disc, which increases volume |
| **Planetary** | Several planet gears orbit a sun gear, with an outer ring gear sharing the load | Various joints paired with QDD | Compact, efficient, durable, backdrivable, torque transparent; the price is that backlash and precision are inferior to the former two |

## Supply Chain Facts (Important, Not Purely Technical)

- Strain-wave gearing was once considered **unsuitable for mass-produced robots**: expensive, few suppliers, difficult to integrate. The change came from three things combined: **expiration of key patents**, **commoditization of crossed roller bearings** (a single bearing can withstand radial, axial, and overturning loads simultaneously, replacing the earlier stacks of multiple bearings), and the maturing of third-party manufacturers.
- The market structure is highly concentrated: Nabtesco holds about 60% of the global RV reducer market; [[LeaderDrive]] holds about 60% of China's domestic strain-wave reducer market. The moat of Japanese manufacturers is not the drawings, but decades of accumulated **real-world gear failure data (tribology)**: gear failure is almost impossible to predict by simulation and only shows up after thousands of hours of running.
- ⚠️ This is being eroded: humanoid OEMs are starting to treat reducers as **high-wear parts replaced every 12–18 months** rather than permanent precision parts. Once the lifetime requirement drops from "ten years of performing heart surgery" to "18 months of folding cardboard boxes", the value of that failure data is greatly diminished, allowing fast-iterating Chinese suppliers to break in. See [[Humanity's Last Machine]].

## vs.

- Difference from [[Quasi-Direct Drive]]: this is the **core axis of disagreement** in current humanoid joint design. Strain-wave gearing gives torque density and precision; QDD gives [[Torque Transparency|torque transparency]] and backdrivability. For a strain-wave design to recover force sensing, it can only add external joint torque sensors (at higher cost).
- Difference from [[Series Elastic Actuator (SEA)]]: SEA **adds** a flexible element to the transmission chain to obtain force sensing; the flexibility of strain-wave gearing is part of **the transmission principle itself** and provides no measurable force information.
- Difference from a "bearing": a reducer **cannot** serve as the structural support of a joint. A joint is subjected simultaneously to radial loads, axial loads, and overturning moments, and these three forces must be borne by bearings. This is exactly why the commoditization of crossed roller bearings is so critical.

## Related

- [[Quasi-Direct Drive]]
- [[Torque Transparency]]
- [[Series Elastic Actuator (SEA)]]
- [[Humanoid Robotics]]
- [[Bill of Materials (BOM)]]
- [[Force Control]]

## Appears in

- [[Humanity's Last Machine]] — comparison of the principles, placement, and trade-offs of the three classes of reducers; reducers account for **45–50%** of humanoid joint cost (the main cause of the actuator cost wall); also records the mindset shift from "permanent precision part → high-wear part" and its impact on the moat of Japanese manufacturers

## Next

- [[Bill of Materials (BOM)]] —— Half the reason strain-wave gearing is a key concept is cost; next, look at its place in the whole-robot BOM and the assessment of how compressible it is.
- [[Quasi-Direct Drive]] —— The opposing solution; only the two pages together make up the complete decision space of joint architecture.
