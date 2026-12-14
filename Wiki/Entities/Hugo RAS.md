---
type: entity
category: system
aliases:
  - Hugo RAS
  - Hugo
  - Hugo Robotic-Assisted Surgery System
  - Medtronic Hugo
domains:
  - Surgery Robotics
tags:
  - surgical-platform
  - RAMIS
  - commercial
  - competitor
updated: 2026-08-29
sources: 1
---

Hugo RAS is [[Medtronic]]'s multiport soft-tissue [[Teleoperation|teleoperated]] surgical robot platform (CE mark 2021; FDA clearance for urologic indications in 2025-12). It is currently **the only non-Intuitive multiport platform whose installed base and clinical volume put it in the same league of conversation as [[da Vinci]]**.

## Key facts

- **The architectural difference is modularity**: instead of a single patient cart, it uses **multiple independent arm carts** (one cart per arm) plus an open 3D console, with a mechanical [[Remote Center of Motion (RCM)|RCM]]. This lets it fit into existing operating rooms and scale the number of arms up or down by procedure. It is a different spatial strategy from the centralized overhead boom of [[da Vinci]] Xi, and shares its lineage of thought with the multi-cart approach of [[Versius]].
- **Regulatory path**: CE 2021 → CE 2022 → **FDA 510(k) 2025-12-03 (product code SCV), indicated for urology** (prostatectomy / nephrectomy / cystectomy, accounting for about 230,000 procedures per year in the US). Submissions for general surgery and gynecology indications come later. ⚠️ Note that it went through 510(k) rather than De Novo, because the SCV pathway had already been opened by the [[da Vinci]] line, so later entrants can cite a predicate.
- **Expand URO is the key evidence**: the largest multiport RAMIS urology IDE trial in the US, with 137 cases (55 prostatectomies · 29 cystectomies · 53 partial/radical nephrectomies). It met its primary safety and effectiveness endpoints and was presented at the 2025 AUA annual meeting. Globally, the system has been used in tens of thousands of urologic / gynecologic / general surgery procedures in **30+ countries**.
- **⭐ The most relevant point for surgical AI: it comes with its own data-side ecosystem**. Touch Surgery Enterprise (derived from Digital Surgery, acquired in 2020) automatically records surgical video and uploads it to the cloud, and has been deployed in **1,500+ operating rooms**; Touch Surgery Aide brings real-time computer vision into the intraoperative robotic workflow. **This is the second closed loop of "complete system + large-scale intraoperative video pipeline" outside [[Intuitive Surgical]]**, corresponding directly to the infrastructure envisioned by [[Surgical Data Science]].
- **Coordinates in the directory** (see [[Med Machina - Medical Robots Directory]]): tags include `Multiple patient carts` · `Mechanical RCM` · `Stereo display` (**not** stereo viewer, i.e., an open console display rather than eyepieces), with only 3 regulatory records. Compared with the 29 for [[da Vinci]] Xi, this directly shows that "the latecomer's indications have not yet expanded".

## Related

- [[Medtronic]] — manufacturer
- [[da Vinci]] · [[Intuitive Surgical]] — primary benchmarks
- [[Versius]] · [[Ottava]] · [[Dexter]] · [[hinotori]] · [[Toumai]] — contemporary multiport competitors
- [[Remote Center of Motion (RCM)]] · [[Teleoperation]] · [[Surgical Data Science]]

## Appears in

- [[Med Machina - Medical Robots Directory]] — morphology tags + 3 regulatory records (FDA 510k 2025 / CE 2021 / CE 2022)
