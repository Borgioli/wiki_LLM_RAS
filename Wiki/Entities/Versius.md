---
type: entity
category: system
aliases:
  - Versius
  - Versius Plus
  - CMR Versius
domains:
  - Surgery Robotics
tags:
  - surgical-platform
  - CMR
  - clinical
  - dataset-source
updated: 2026-12-05
sources: 5
---

Versius is the modular laparoscopic surgical robot platform from [[CMR Surgical]] (UK). It matters in this vault not as a competing device, but because it is **the only large-scale source of clinical procedure data in [[Open-H-Embodiment]]**.

## Key facts

- **Clinical procedure data**: 6 datasets under `Surgical/cmr_surgical/` in [[Open-H-Embodiment]] are named directly after procedures or tasks: **cholecystectomy (gallbladder removal) · prostatectomy (prostate removal) · inguinal_hernia (inguinal hernia) · hysterectomy (uterus removal)** + dry_box + peg_transfer.
  > ⭐ This is **the only substantial body of real clinical procedure data** in that dataset (most of the rest is dry-box/ex-vivo/simulation tasks), and it is also why the released [[Cosmos-H-Surgical]] model can cover clinical scenarios.
- **Action representation**: the [[Open-H-Embodiment]] model card records that the Versius kinematic action is a **hybrid relative action**, and points the source of the definition directly to [[Surgical Robot Transformer (SRT)]] (arXiv 2407.12998). That is, the relative action representation proposed by [[Axel Krieger]]'s group is used in the data representation of a **commercial clinical platform**.
- **Integration with a real-time world model**: [[Cosmos-H-Dreams]] collaborated with CMR Surgical + Cambridge Consultants to connect real-time generative simulation to the Versius **surgeon console**, demonstrating that this approach is not tied exclusively to [[dVRK (da Vinci Research Kit)|dVRK]].
- **Commercial progress** (vault `Daily/` morning briefings): Versius Plus received FDA clearance for the cholecystectomy indication in 2025-12, after which CMR began US commercialization; the company has announced a cumulative total of over 45,000 patients treated worldwide.

> 💡 Division of roles with [[dVRK (da Vinci Research Kit)|dVRK]]: dVRK is a **research platform** (retired complete systems + open-source control electronics, allowing every layer of control to be modified), whereas Versius is an **in-service clinical platform** (data comes from real surgeries, but the control stack is closed). The two coexist in Open-H, covering exactly the two ends: "modifiable but non-clinical" and "clinical but not modifiable".

## Related

- [[CMR Surgical]] — manufacturer
- [[Open-H-Embodiment]] — source of the 6 clinical procedure datasets
- [[Cosmos-H-Surgical]] · [[Cosmos-H-Dreams]] — users/integrators
- [[Surgical Robot Transformer (SRT)]] — source of the definition of its action representation
- [[dVRK (da Vinci Research Kit)]] · [[da Vinci]] · [[Intuitive Surgical]] — comparison platforms

## Appears in

- [[Open-H-Embodiment]] — source of clinical procedure data
- [[Cosmos-H-Dreams]] — connected to the surgeon console via CMR Surgical + Cambridge Consultants
- [[Cosmos-H-Surgical]] — the released model covers Versius clinical procedures
- [[Med Machina - Medical Robots Directory]] -- device entry: morphology tags (multiple patient carts / software RCM) + four regulatory records + representative literature, allowing axis-by-axis comparison with [[da Vinci]]
