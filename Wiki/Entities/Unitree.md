---
type: entity
category: org
aliases:
  - Unitree
  - Unitree Robotics
domains:
  - Robotics
tags:
  - china
  - humanoid
  - legged-robot
  - hardware
  - supply-chain
updated: 2026-07-27
sources: 5
---

Unitree (Unitree Robotics) is a legged-robot company founded by Xingxing Wang in 2016 and headquartered in Hangzhou. It opened up the quadruped and humanoid markets through **extremely low prices + vertical integration**, and is the most frequently cited example of the capability of China's robotics hardware supply chain.

## Key facts

- Product line: quadrupeds Laikago / A1 / Go1 / [[Unitree Go2]] / B2 → humanoids H1 (2023) / [[Unitree G1]] (29-DoF, bringing humanoid prices down to the ten-thousand-dollar level). The quadruped platforms have become the de facto standard affordable hardware in academia.
- **Actuator economics** (field-visit data from [[Humanity's Last Machine]]): joint actuators average about ¥2000 (~$300) each, with an average of 25–30 per robot. Internal cost breakdown of an actuator: [[Strain-Wave Reducer|reducer]] 45–50%, motor 20–25%, encoder 10–15%, the rest about 10%. This set of figures is the main empirical anchor for judging how far a humanoid [[Bill of Materials (BOM)]] can be driven down.
- ⚠️ **The actuator count is rising rather than falling**: it has grown from 23–26 in early models to the 29–31 planned for 2026 — exactly the opposite of the cost logic that "approaching a $20k BOM requires reducing the amount of actuation". This is the tension most worth watching in the current humanoid cost narrative.
- Alongside [[Tesla Optimus]], it is one of the two main OEM reference points around which China's supplier ecosystem is organized.

## Related

- [[Unitree G1]]
- [[Unitree Go2]]
- [[Humanoid Robotics]]
- [[Locomotion]]
- [[Bill of Materials (BOM)]]
- [[Strain-Wave Reducer]]
- [[Quasi-Direct Drive]]
- [[Tesla Optimus]]

## Appears in

- [[Humanity's Last Machine]] — the main data source for actuator unit price / count / cost breakdown; appears in the supplier analysis as a core OEM in China's supply-chain ecosystem
- [[Claude Plays Robotics]] — its [[Unitree Go2]] / [[Unitree G1]] serve as real-robot and simulation evaluation platforms for LLM-as-controller
