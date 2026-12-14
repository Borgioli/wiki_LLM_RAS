---
type: concept
aliases:
  - QDD
  - Quasi-Direct Drive (QDD)
  - Proprioceptive Actuator
domains:
  - Robotics
tags:
  - concept
  - hardware
  - actuator
  - force-control
  - humanoid
updated: 2026-07-27
sources: 2
---

# Quasi-Direct Drive

**Quasi-Direct Drive (QDD)**: a joint drive architecture that pairs a large-diameter motor of high torque density with a **very low reduction ratio** (generally <~20:1, usually a single-stage planetary reduction), so that external torque applied at the output can be transmitted back to the motor current almost without loss. It sits between "direct drive" (no reduction, insufficient torque) and "high reduction ratio" (harmonic/cycloidal, 50:1–100:1, enough torque but masked by friction). It is called "quasi" direct drive precisely because it retains the **backdrivability and [[Torque Transparency|torque transparency]]** of direct drive while using a little reduction to buy back usable torque.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: to achieve torque density, traditional robot joints commonly use high-ratio gears, at the cost that gear friction and stiffness "hide" the force information at the output: the robot cannot feel what it has bumped into, and the only remedy is to add a layer of expensive joint torque sensors. The idea behind QDD is to step back from "add sensors" to "change the mechanics": lower the reduction ratio, and the motor's own current becomes the torque sensor. This approach was popularized on legged robots by the MIT Cheetah series (proprioceptive actuator), and subsequently became one of the mainstream solutions for quadruped and some humanoid joints.
- **What would happen if it disappeared** (counterfactual): legged controllers that rely on proprioception for contact detection and foot placement estimation would either fail or be forced to equip every joint with a torque sensor, greatly increasing cost and points of failure; trial-and-error learning with [[Reinforcement Learning|RL]] on real hardware would become significantly harder because tactile/force information would be masked by friction; human-robot safety would also regress to the passive scheme of "software current limiting + external force sensing", instead of the mechanism itself being compliant and backdrivable.

## Prerequisites

- [[Manipulator Equations]] → [[Force Control]] → [[Torque Transparency]] → (this concept)

## Variants / Lineage

- **Direct Drive**: no reduction at all, best torque transparency but torque density too low; practically unused in real humanoids/quadrupeds.
- **QDD (this concept)**: reduction ratio <~20:1, usually single-stage planetary; the workhorse for hip/knee joints in quadrupeds (MIT Mini Cheetah, the [[Unitree]] family) and some humanoids.
- **[[Series Elastic Actuator (SEA)]]**: another route to force sensing and compliance: insert a physical spring into the drivetrain and obtain force by measuring spring deflection; bandwidth is limited by the spring, but it is more forgiving of impacts.
- **High reduction ratio ([[Strain-Wave Reducer]] / cycloidal RV)**: the other end of torque density and precision, see vs. below.

## vs.

| Concept | Difference |
|---|---|
| [[Strain-Wave Reducer]] | The harmonic drive is the opposite of QDD: 50:1–100:1, near-zero backlash, best strength-to-weight ratio, but essentially non-backdrivable with low torque transparency. Choosing between them is essentially choosing "torque density vs. ability to sense" |
| [[Series Elastic Actuator (SEA)]] | SEA gains force sensing by **adding an elastic element**; QDD gains force sensing by **removing gears**. SEA is friendlier to impacts but limited in control bandwidth, while QDD has high bandwidth but lacks natural cushioning |
| [[Underactuation]] | Underactuation is a system property of "more degrees of freedom than actuators"; QDD is a choice of transmission architecture for a single joint, and the two are orthogonal |
| [[Compliance]] | QDD provides **backdrivable mechanical transparency**, while compliant behavior is still produced by the controller (impedance/admittance); SEA is what builds compliance into the hardware |

## Related

- [[Torque Transparency]]
- [[Strain-Wave Reducer]]
- [[Series Elastic Actuator (SEA)]]
- [[Force Control]]
- [[Locomotion]]
- [[Humanoid Robotics]]
- [[Sim-to-Real Transfer]]
- [[Compliance]]

## Appears in

- [[Humanity's Last Machine]] — explicitly characterizes QDD vs. high reduction ratio as the **core divergence** in current humanoid joint design, and gives a table of criteria (torque transparency / backdrivability / RL compatibility); it also points out that the mental shift of the reducer "from a precision permanent part to a high-wear part" is precisely the precondition that opened up this debate
- [[RM L02 - Robot Hardware and Motor Control]] — the classroom perspective on joint stiffness control and transmission selection

## Next

- [[Torque Transparency]] —— the entire value of QDD rests on this one quantity; first get clear on "what exactly transparency means and how to measure it", and only then can you judge whether a specific joint design is truly QDD.
- [[Strain-Wave Reducer]] —— only by understanding the opposite side can you grasp the true shape of the trade-off: why shoulders/elbows/wrists still make heavy use of harmonic drives, while hips/knees are moving toward QDD.
