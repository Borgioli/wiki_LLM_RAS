---
type: entity
category: system
aliases:
  - Maestro
  - Moon Surgical Maestro
  - ScoPilot
  - Moon Surgical
domains:
  - Surgery Robotics
tags:
  - surgical-platform
  - surgical-assistant
  - commercial
  - autonomy
  - computer-vision
updated: 2026-08-29
sources: 1
---

Maestro is a laparoscopic **collaborative assistant** from Moon Surgical (France / USA) rather than a leader-follower surgical platform: two robotic arms hold the scope and retract beside the surgeon, who still stands at the bedside holding conventional laparoscopic instruments. Its value in this vault is not as a competitor to [[da Vinci]], but as **a commercial instance of the lowest rung in the grading of autonomy**.

## Key facts

- **By lineage, a modern successor to AESOP**: the directory directly likens its ScoPilot to AESOP (Computer Motion's voice-controlled scope-holding arm of the 1990s, a different path contemporaneous with [[da Vinci]]). Its tags are `Collaborative control` + `Autonomous` + `Multiple ports`, with **no** `Teleoperated` -- among all 35 RAMIS systems in the full table, this combination is almost unique.
- **⭐ It brings "autonomy" down to a granularity that can actually get regulatory clearance**: ScoPilot uses computer vision to control the scope automatically, letting the surgeon **operate three instruments with two hands** without having to let go to adjust the view. This is typical low-level autonomy in [[Levels of Autonomy (LASR)]] (the machine is responsible for one clearly defined subtask, while the human retains full control over therapeutic actions) -- **the field's debates about autonomous surgery mostly remain at the demonstration stage, whereas this level has already obtained FDA clearance and entered commercial operating rooms**.
- **Regulatory**: the Maestro system itself received FDA 510(k) in 2024-06 (product code QZB) + CE / CE MDR in 2023; **ScoPilot received separate FDA clearance in 2025-03**, with **a Predetermined Change Control Plan (PCCP) approved at the same time** -- that is, it allows the AI model to be iterated without a new submission. ⚠️ This PCCP is worth remembering in its own right: it is a concrete answer, already in effect, to "how can learning-based surgical AI coexist with regulation", and it directly addresses the "regulatory pathway" open question in the [[Surgery Robotics]] hub.
- **On the compute side, it plugs into the general AI ecosystem**: ScoPilot is the first AI application to **run [[NVIDIA]] Holoscan locally and intraoperatively** on a commercial surgical robot platform. The commercial Maestro has treated 1,100+ cases in the US and Europe (general surgery / bariatric / gynecology / urology).

## Related

- [[Levels of Autonomy (LASR)]] — the main conceptual anchor of this page
- [[NVIDIA]] — ScoPilot runs on Holoscan
- [[da Vinci]] · [[Hugo RAS]] · [[Ottava]] — the leader-follower platforms for comparison
- [[Surgical Tool Detection]] · [[Surgical Data Science]]

## Appears in

- [[Med Machina - Medical Robots Directory]] — the rare tag combination of `Collaborative control` + `Autonomous` without `Teleoperated`, plus 3 regulatory records
