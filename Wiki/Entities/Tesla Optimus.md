---
type: entity
category: system
aliases:
  - Optimus
  - Tesla Bot
domains:
  - Robotics
tags:
  - humanoid
  - hardware
  - supply-chain
  - BOM
updated: 2026-07-27
sources: 2
---

Tesla Optimus is [[Tesla]]'s general-purpose humanoid robot program, announced in 2021 and iterating on physical robots since 2023. In this wiki it appears mainly as a **reference system for the humanoid BOM and supply chain**, not as algorithmic work.

## Key facts

- **BOM reference**: Morgan Stanley's "The Humanoid 100" value chain report uses the Optimus BOM structure as its sample; the cost analysis in [[Humanity's Last Machine]] takes this as its starting point and asks "what it would take to reach the ~$20k BOM Musk talks about". The conclusion is that actuators (the [[Strain-Wave Reducer|reducer]] accounts for 45–50% of joint cost) form a structural cost wall.
- **Design instability**: Actuators and sensors were almost completely redesigned between Gen-1 and Gen-2. This is used to explain the logic behind the behavior of US capital: building a dedicated factory in a high-cost region for a design that may change 12 months later is not viable, so money flows to software rather than to hardware production capacity.
- **Supply chain status** (as of when that source was written): Mass production had not yet started, and Chinese suppliers had received early guidance that "the target for mass production is the second half of 2026", not mass production contracts; the publicly circulating "supplier lists" should therefore be understood as **companies currently being engaged**, not approved suppliers.
- **Financial effect of supplier lists**: In China's public markets, a single announcement of "becoming a Tesla supplier" can push a share price up by as much as 50% — carrying over the historical expectation from the EV ramp-up period, when suppliers supporting Tesla earned excess returns.
- Hardware approach: It pursues a highly anthropomorphic dexterous hand (in contrast to Sunday Robotics' three-finger design, see [[Dexterous Manipulation]]); on compute it is the sole exception to [[NVIDIA]] Jetson's near-monopoly — in-house silicon co-optimized with its own networks, although this kind of vertical integration only pays off at extremely large scale.

## Related

- [[Tesla]]
- [[Unitree]]
- [[Humanoid Robotics]]
- [[Bill of Materials (BOM)]]
- [[Strain-Wave Reducer]]
- [[Dexterous Manipulation]]
- [[Tactile Sensing]]
- [[NVIDIA]]

## Appears in

- [[Humanity's Last Machine]] — as the reference model for the BOM analysis, the core OEM in the supply chain chapter, and a representative case of the "US AI + Chinese manufacturing" hybrid model
