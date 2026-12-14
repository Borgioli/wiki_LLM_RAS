---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_An Open-Source Research Kit for the da Vinci Surgical System (dVRK)]]"
authors: Peter Kazanzides, Zihan Chen, Anton Deguet, Gregory S. Fischer, Russell H. Taylor, Simon P. DiMaio
venue: ICRA 2014 (IEEE Intl. Conf. on Robotics and Automation)
date: 2014-05-31
tags: [surgical-robotics-platform, da-vinci, dvrk, teleoperation, fpga, open-source-hardware, plwm-background]
updated: 2026-07-23
aliases: [dVRK paper, da Vinci Research Kit paper, Open-Source Research Kit for da Vinci]
---
> This card is the source card for the dVRK **foundational paper** (Kazanzides et al., ICRA 2014); for the **entity page** of the platform of the same name (a summary of platform facts), see [[dVRK (da Vinci Research Kit)]] (Entities/).

## TL;DR

What it delivers is not an algorithm but an **open-source hardware + software platform**: it pairs the first-generation [[da Vinci]] (Classic) arms retired from hospitals (2 MTM master manipulators + 2 PSM slave manipulators + stereo viewer + foot pedals) with a pair of in-house open-source electronic boards (an IEEE-1394 FPGA control board + a Quad Linear Amplifier) and an open-source software stack (the cisst/SAW component framework + a ROS bridge), so that researchers can modify code at **every level of control** (joint-level current servo → teleoperation → application). The core architecture is **centralized computation + distributed I/O**: control computation is concentrated on a single Linux PC, while low-latency I/O is distributed over IEEE-1394a (≤400 Mbits/sec) to FPGA nodes beside each arm, using asynchronous transfers to sustain a 1 kHz servo loop across 8 nodes. By the time of publication it had already been deployed at 11 institutions (JHU/WPI/Stanford/UBC were the first batch), and it has since become a common research platform on which multiple labs **share the same hardware** for research on autonomous surgery and teleoperation.

## Key contributions / claims

- The supply chain of "reusing retired clinical systems + open-source electronics and control" makes "a surgical research platform accessible to everyone" economically viable, getting around the wall of Intuitive's read-only research interface, where "you cannot change the control algorithms"
- centralized computation + distributed I/O: broadcast + peer-to-peer transfers cut 8-node I/O from 560 μs to about 100 μs, preserving the 1 kHz force control loop
- Safety is built into the hardware layer: the FPGA firmware includes a watchdog (1–340 ms) + current safety checks, and the QLA has normally-open safety relays, so it does not depend on the PC staying alive
- Three pluggable software layers (primitive / object-oriented / component-based) + a ROS bridge, to avoid becoming an isolated silo; a public git + wiki + mass-production batches sustain the research community

## Involved

- Entities: [[Peter Kazanzides]] (first author) · [[Russell Taylor]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]] · [[da Vinci]] · [[Intuitive Surgical]] · [[Johns Hopkins University]] · [[ROS2]]
- Concepts: [[Teleoperation]] · [[Force Control]] · [[Sim-to-Real Transfer]] (downstream simulation bridging)

## Related sources

- [[Cosmos-H-Surgical]] · [[SRT-H]] —— the physical foundation for downstream autonomous surgery work that collects data / performs real-robot validation on the dVRK
- [[EndoNet (Cholec80)]] · [[CholecT50 (Data Splits and Metrics)]] · [[SurgToolLoc (SurgVU Challenges)]] —— the lineage of surgical data/platforms ingested in the same batch
- [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] (Week 17–20 surgery-specific layer)

> See the original text for details.
> Frozen (codex review + PDF verification, 2026-07-23).
</content>
