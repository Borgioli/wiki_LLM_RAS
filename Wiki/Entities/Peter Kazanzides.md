---
type: entity
category: person
aliases:
  - Peter Kazanzides
  - Kazanzides
domains:
  - Surgery Robotics
tags:
  - person
  - JHU
  - LCSR
  - dVRK
  - infrastructure
updated: 2026-10-28
sources: 8
---

Peter Kazanzides is a researcher at [[Johns Hopkins University]] / [[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]] and the **first author** of the [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)|dVRK paper]] (ICRA 2014), that is, the lead of the shared hardware platform on which the vast majority of experiments in this vault's surgical domain depend.

## Why this page matters

In this vault, Kazanzides's influence shows up not through citation counts but through **infrastructure**:

> [[dVRK (da Vinci Research Kit)]] equips first-generation da Vinci systems retired from hospitals with in-house open-source electronics (IEEE-1394 FPGA control board + Quad Linear Amplifier) and an open-source software stack (cisst/SAW + ROS bridge), allowing researchers to modify **every layer of control**. It had already been deployed at 11 institutions at the time of publication.
>
> As a result, datasets from multiple institutions in [[SRT-H]] · [[Surgical Robot Transformer (SRT)]] · [[Cosmos-Surg-dVRK]] · [[ORBIT-Surgical]] · [[CRCD Dataset]] · [[Open-H-Embodiment]] **run on the same hardware**: this is the precondition that makes [[Policy Evaluation|cross-institution policy evaluation]] and OOD experiments across collection environments possible.

Two engineering points worth noting (see the source card): a **centralized computation + distributed I/O** architecture that uses broadcast + point-to-point to cut 8-node I/O from 560 μs to about 100 μs, preserving the 1 kHz force control loop; and **safety built into the hardware layer** (FPGA watchdog + current safety check + normally-open safety relay), which does not depend on the PC staying alive.

## Key facts

- Coauthors of the dVRK paper: Zihan Chen · Anton Deguet · Gregory S. Fischer (WPI) · [[Russell Taylor]] · Simon P. DiMaio ([[Intuitive Surgical]]). **Academia and the vendor are co-signatories**, which is the key to the platform being able to legitimately reuse complete retired systems.
- His research orientation leans toward **systems engineering for medical robotics**: real-time control, system safety, and reusable platform architectures, complementing more algorithm-oriented peers.

> ℹ️ Not verified within the vault: faculty title and current position, specific early experience in commercializing orthopedic surgical robots, and other projects led.

## Related

- [[dVRK (da Vinci Research Kit)]] — platform he leads
- [[Johns Hopkins University]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]]
- [[Russell Taylor]] · [[Gregory Hager]] — LCSR colleagues
- [[Intuitive Surgical]] · [[da Vinci]]
- [[Teleoperation]] · [[Force Control]]

## Appears in

- [[An Open-Source Research Kit for the da Vinci Surgical System (dVRK)]] — first author
SurgPose - Articulated Robotic Surgical Tool Pose Estimation — coauthor; the dVRK's ability to "precisely repeat the same trajectory" is the precondition for this dataset's annotation scheme
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]] — last author (Barragan et al., ISMR 2024): learns the errors of the real dVRK and injects them into the AMBF simulator, reducing the sim–real pose difference from 5.0 → 1.3 mm
