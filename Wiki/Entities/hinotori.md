---
type: entity
category: system
aliases:
  - hinotori
  - Hinotori
  - hinotori Surgical Robot System
  - Medicaroid
domains:
  - Surgery Robotics
tags:
  - surgical-platform
  - RAMIS
  - commercial
  - competitor
  - japan
updated: 2026-08-29
sources: 1
---

hinotori is a multi-port RAMIS platform from Medicaroid (a Kawasaki Heavy Industries × Sysmex joint venture, Kobe). **In 2020 it became the first Japanese-made surgical robot to receive regulatory approval in Japan**, and in 2026-07 it obtained CE certification and entered Europe.

## Key facts

- **It is one of the few platforms to enter surgery from an industrial robot maker's lineage**: Kawasaki Heavy Industries provides the robotic arm engineering capability, and Sysmex provides in-vitro diagnostics and hospital channels. The tags in the directory are `Software RCM` + `Motorized table` + `Single patient cart`. **Software RCM** means the remote center of motion is guaranteed by the control law rather than by the mechanical structure, which is a different safety argument from the mechanical RCM of [[da Vinci]] / [[Hugo RAS]] / [[Dexter]] ([[Versius]] also uses software RCM).
- **Its expansion order puts non-US markets first**: Japan 2020 → Singapore 2023 → Malaysia 2024 → Vietnam → **CE 2026-07-10** (covering urology / general surgery / gynecology / thoracic surgery). Cumulative worldwide volume is about **20,000 procedures**. **It has not yet filed with the FDA**, which explains why it has only 1 regulatory record (CE MDR 2026) in a directory based mainly on FDA data, even though it is the third non-Intuitive platform worldwide with real clinical volume. ⚠️ This is the best illustration of the "US-centric bias" warning in [[Med Machina - Medical Robots Directory]].
- **Clinical literature is its strong point**: the directory lists **9 publications**, the most of any non-Intuitive platform in the whole table (the first 10 liver resection cases, a retrospective comparison of robotic sacrocolpopexy with [[da Vinci]], spleen-preserving distal pancreatectomy, etc.). **This matters directly for surgical AI: cross-platform generalization research needs public clinical data from platforms other than da Vinci, and hinotori is currently the most realistic second source.**
- In 2026-05, Kawasaki Heavy Industries opened a development center in San Jose together with [[NVIDIA]], Analog Devices, Microsoft, and Fujitsu. The first set of directions includes hinotori: an industrial robot giant is connecting its surgical platform to the general-purpose AI compute ecosystem.

## Related

- [[da Vinci]] · [[Intuitive Surgical]] — benchmark
- [[Hugo RAS]] · [[Ottava]] · [[Versius]] · [[Toumai]] — contemporary competitors (the last is likewise a platform from outside Europe and the US)
- [[Remote Center of Motion (RCM)]] — on the software RCM side
- [[NVIDIA]] · [[Teleoperation]]

## Appears in

- [[Med Machina - Medical Robots Directory]] — the contrast between 9 publications (the most of any non-Intuitive platform in the whole table) and only 1 regulatory record is direct evidence of the directory's US-centric bias
