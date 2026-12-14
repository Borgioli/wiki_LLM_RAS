---
type: concept
aliases: [SEA, Series Elastic Actuator (SEA)]
domains: [Robotics]
tags: [concept, hardware, force-control]
updated: 2026-08-03
sources: 1
---
A **Series Elastic Actuator (SEA)** inserts a spring in series between the motor and the load, obtaining joint torque indirectly by measuring the spring deflection (with known stiffness), while also letting the spring cushion impacts. Representative products include Rethink Baxter/Sawyer (stiffness of about ~100 Nm/rad).

## Why It Matters
- Spring deflection serves as force sensing, making it the hardware foundation for low-cost, high-bandwidth closed-loop [[Force Control]].
- It "feels soft" and can be pushed directly by a human hand, which makes it very well suited to safe human-robot interaction.
- The cost is reduced position control accuracy and a control bandwidth limited by the mechanical resonant frequency of the spring.

## vs.

- **vs. [[Quasi-Direct Drive]]**: **Two opposite routes to the same goal.** SEA gains force perception by **adding an elastic element** (measuring spring deflection), whereas QDD gains it by **removing the gears** (a low reduction ratio lets motor current directly reflect external forces). SEA is more forgiving of impacts (the spring absorbs energy), but its control bandwidth is capped by the spring resonant frequency; QDD has high bandwidth but lacks natural cushioning. The hips and knees of quadrupeds/humanoids take the QDD route, while SEA is more common in collaborative arms.
- **vs. [[Compliance]]**: SEA is the representative example of **building compliance into the hardware** -- the spring is still there even if the controller crashes. The compliance produced by impedance control, by contrast, is a software behavior that vanishes when power is cut. This difference is substantive in safety certification.
- **vs. wrist F/T sensor**: Both can measure force, but at different locations -- an F/T sensor mounted at the end effector measures only the resultant wrench and provides no cushioning; SEAs are distributed across every joint, providing both measurement and mechanical compliance.

## Related
- [[Force Control]]
- [[Contact Mechanics]]

## Appears in
- [[RM L02 - Robot Hardware and Motor Control]]
