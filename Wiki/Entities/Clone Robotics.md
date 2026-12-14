---
type: entity
category: org
aliases:
  - Clone
  - Protoclone
  - Myofiber
domains:
  - Robotics
tags:
  - humanoid
  - artificial-muscle
  - hydraulic
  - biomimetic
  - hardware
updated: 2026-07-27
sources: 1
---

Clone Robotics is a Polish biomimetic robotics company (founded in 2021) that drives the humanoid body with **hydraulic artificial muscles** rather than motors plus gear reducers, making it a representative unconventional route that bypasses the mainstream actuator architecture.

## Key facts

- In-house **Myofiber** artificial muscle: a mesh sleeve with a built-in bladder; pumping in hydraulic fluid expands the bladder and contracts the mesh tube, mimicking the way muscle fibers contract.
- Product line: Clone Hand (2023, 37 hydraulic muscles) → Clone Torso (2024) → Protoclone (full-body humanoid, about 1000 artificial muscles, an anatomically human-like skeleton-joint-tendon structure).
- **Why it matters in cost analysis**: the conclusion of [[Humanity's Last Machine]] that "actuators are an incompressible cost wall" explicitly **applies only to conventional electric actuators**. Companies taking the artificial muscle route (Clone with hydraulics, Allonic with pneumatics) completely bypass the cost of [[Strain-Wave Reducer|gear reducers]] and precision bearings, but take on a different set of constraints in exchange: valves, fluid management and sealing.
- This route is therefore a branch that must be considered separately when judging whether "a $20k BOM is possible", rather than a variant of the main line.

## Related

- [[Bill of Materials (BOM)]]
- [[Strain-Wave Reducer]]
- [[Quasi-Direct Drive]]
- [[Humanoid Robotics]]
- [[Soft Robotics]]
- [[Series Elastic Actuator (SEA)]]

## Appears in

- [[Humanity's Last Machine]] — as an explicit exception in the cost analysis: the artificial muscle route bypasses the cost of gear reducers/precision bearings, but introduces fluid system constraints
