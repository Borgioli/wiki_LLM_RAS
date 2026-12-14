---
type: concept
aliases:
  - BOM
  - Whole-Machine Cost Structure
domains:
  - Robotics
tags:
  - concept
  - hardware
  - cost
  - supply-chain
  - humanoid
updated: 2026-07-27
sources: 2
---

# Bill of Materials (BOM)

**Bill of Materials (BOM)**: a structured list of all the parts needed to build a machine, together with their costs. In the robotics context, BOM analysis is not just accounting work: it is the primary lens for judging whether a hardware design **can scale**. You break the whole machine into subsystems and ask of each item, "as production volume rises, does this item's cost fall quickly, slowly, or not at all?"

The key distinction is **structurally expensive vs. compressible**: the cost of the former is locked in by physics and manufacturing process constraints, and mass production does not help; the latter has simply not reached scale yet, or is a temporary price paid for an immature design.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: the robotics field has long brushed off the cost problem with "it will naturally come down with scale," but this intuition comes from consumer electronics (Moore's law + wafer scale). Mechanical parts do not follow that curve. BOM compressibility analysis forces you to make "what will cost reduction rely on" concrete: whether it is squeezing supplier prices, platform reuse, vertical integration, or whether you must **change the design**.
- **What would happen if it disappeared** (counterfactual): without this layer of analysis, it is easy to misread "a certain supplier's quote dropped 30%" as "this path is viable," and so keep investing in an architecture that can never reach the cost ceiling; it would also be impossible to judge whether a robotics company's announced target price is an engineering roadmap or a marketing number.

## Prerequisites

- (Basic familiarity with hardware subsystems) [[Strain-Wave Reducer]] / [[Quasi-Direct Drive]] / [[Tactile Sensing]] → (this concept)

## Analytical Framework: Three Types of Cost

| Type | Criterion | Humanoid examples |
|---|---|---|
| **Structurally expensive** | Cost stems from tightly coupled physical constraints (tolerances, yield, fatigue life) and does not benefit from the electronics cost curve | Actuator/joint assemblies, dexterous hands |
| **Temporary cost of design immaturity** | Expensive today because redundancy/customization is used to cover for immature algorithms or calibration; disappears naturally as capability improves | Sensing and perception (redundant sensors compensating for a brittle perception stack), custom PCBs and BMS in the prototype phase |
| **Compressible through scale and process** | Follows the conventional manufacturing optimization curve: bulk purchasing, die casting, part consolidation, injection molding replacing machining | Structural parts, battery pack, control boards |

## Case Study: The BOM Structure of Humanoid Robots

Measured/interview data from [[Humanity's Last Machine]] (using the [[Tesla Optimus]] BOM structure and Morgan Stanley's "The Humanoid 100" value chain report as references, and pressing the question "what would it take to get to a ~$20k BOM"):

- **Actuators and joint assemblies — the largest and least compressible**: [[Unitree]] joint actuators average about ¥2000 (~$300) each, with 25–30 per robot. Internal breakdown: [[Strain-Wave Reducer|reducer]] **45–50%**, motor 20–25% ($50–60), encoder 10–15%, the rest about 10%. The compression ceiling is about **2–3×**.
- **Hands and end effectors**: the subsystem with the highest $/kg. [[Tactile Sensing|Tactile sensors]] account for ~40% (~$900, about 60 units of 1cm² across both hands), coreless motors ~30%, miniature lead screws/reducers ~20%, structural parts ~10%.
- **Sensing and perception**: the only major item with **3–5×** headroom, because today's cost comes mainly from redundancy rather than from the devices themselves.
- **Compute and electronics / battery / structural parts**: smaller shares with clear paths (NVIDIA's near-monopoly makes compute hard to reduce in price; batteries ride directly on the EV supply chain).

**Core conclusion**: the humanoid cost curve is **more like a car's than an iPhone's**. Cost reduction comes from platform reuse, vertical integration, architectural simplification, and cutting unnecessary capabilities; software, sensing, and electronics cannot rescue an "over-actuated or over-instrumented" mechanical design. So the real lever is **reducing the amount of actuation** (fewer joints, simpler gear trains, shared actuation modules, trading precision for compliance), not squeezing prices.

> ⚠️ Tension: the industry is currently moving in the opposite direction — the number of actuators in [[Unitree]] robots has increased from 23–26 in early models to 29–31 planned for 2026.

## vs.

- Difference from **COGS / unit economics**: the BOM is only material cost and excludes assembly labor, yield loss, testing, warranty, and amortization; a robot's actual COGS is usually significantly higher than its BOM.
- Difference from **selling price / TCO**: what actually drives the customer's decision is total cost of ownership (including deployment retrofits, downtime, maintenance, and part replacement). The "reducers replaced every 12–18 months" mentioned in this note is a cost transfer **from BOM to TCO**.
- Unlike algorithmic concepts such as [[Sim-to-Real Transfer]]: the BOM is the constraint surface of **hardware feasibility**, and it often determines whether a form factor can be commercialized before the algorithms do.

## Related

- [[Strain-Wave Reducer]]
- [[Quasi-Direct Drive]]
- [[Tactile Sensing]]
- [[Humanoid Robotics]]
- [[Dexterous Manipulation]]

## Appears in

- [[Humanity's Last Machine]] — the entire second half is a complete analysis of humanoid BOM compressibility; it puts forward the two core judgments that "actuators are the only real cost wall" and "the cost curve looks like a car's, not an iPhone's," and gives the itemized shares for each subsystem

## Next

- [[Humanoid Robotics]] — BOM conclusions are only meaningful when placed back in the context of the whole machine's form and purpose: different use cases justify completely different architectures and cost ceilings.
- [[Dexterous Manipulation]] — "how dexterous does a hand really need to be" is currently the largest cost degree of freedom; the answer to this technical question directly determines how far the BOM can be compressed.
