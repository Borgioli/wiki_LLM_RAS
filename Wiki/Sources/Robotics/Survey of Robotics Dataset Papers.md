---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Dataset/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, dataset, cross-embodiment, human-data, scaling]
updated: 2026-08-03
---

## TL;DR

A survey that reads three dataset papers together: DROID, EgoVerse, and Open X-Embodiment. The main argument is that **for robots to move beyond "lab-customized policies", what is missing is not algorithms but interaction data on the order of magnitude found in NLP/CV**, and the three papers represent three complementary paths to filling the data gap: DROID does distributed multi-institution teleoperation with unified hardware, OXE aggregates existing data spanning 22 embodiments, and EgoVerse treats egocentric human demonstrations as a first-class data source. The survey lands on the scaling conditions and failure boundaries of each of these three paths, rather than recounting the papers one by one.

## Key Contributions / Claims

- **DROID** (18 institutions / 50 collectors / 12 months): unified [[Franka Panda]] + Robotiq 2F-85 + Zed stereo camera + Quest 2 teleoperation, yielding 76k successful trajectories (~350 h), 564 scenes, 86 task verbs, and 52 buildings. The core judgment is that **scene diversity drives generalization more than trajectory count**: co-training with [[Diffusion Policy]] gives +22% absolute success rate over pure in-domain data, and +17% over OXE co-training in OOD scenes.
- **OXE** (21 institutions / 34 labs): unifies 60 existing datasets into RLDS, covering 22 embodiments, 1M+ trajectories, 527 skills, and 311 scenes; action alignment is only **coarse-grained** (7-dim end-effector + gripper, normalized independently per dataset and then discretized into 256 bins), deliberately leaving the physical meaning of the original action spaces unchanged.
- **OXE's capacity conclusion**: [[RT-1]]-X (35M) averages +50% over the original methods on small datasets, but underfits on large datasets; only [[RT-2]]-X (55B) can truly exploit cross-embodiment data, and it exhibits **emergent skill transfer**: on the Google Robot, it executes skills that appear only in the Bridge/WidowX data, an improvement of about 3× over RT-2.
- **EgoVerse** (Georgia Tech / [[Stanford University]] / [[UC San Diego]] / [[ETH Zurich]] / [[MIT]] / [[Meta AI]]): 1362 h, 79692 episodes, 1965 tasks, 240 scenes, 2087 demonstrators; collected with three tiers of hardware (Project Aria glasses + industrial-grade wearables + head-mounted iPhone), accompanied by the EgoDB cloud-based "living dataset" infrastructure.
- **A key qualification from EgoVerse**: joint training on human data + robot data gives up to +30%, but **positive scaling appears only when "aligned human-robot data" exists as an anchor**; demonstrator diversity dominates cross-embodiment generalization, while scene diversity dominates cross-environment generalization.
- **Methodology shared by all three**: cross-institution collaboration rather than single-lab collection, open-sourcing in a unified format, treating diversity (rather than trajectory count) as the core metric, language instruction annotation, and a 50/50 batch **co-training** paradigm (small-scale in-domain + large-scale diverse data) rather than pretraining + fine-tuning.
- **Common shortcomings**: all focus mainly on manipulation (little coverage of mobile/bimanual/dexterous hands); evaluation benchmarks are not unified, so numbers cannot be directly compared across papers; the data is skewed toward home and office scenes. DROID uses a single embodiment, so it cannot study embodiment transfer, and it discards 16k failed trajectories; OXE's coarse-grained alignment loses details of embodiment kinematics, and it gives no criterion for "when positive transfer holds".

## Involves

- Entities: [[Open X-Embodiment]] · [[RT-1]] · [[RT-2]] · [[Franka Panda]] · [[Stanford University]] · [[UC Berkeley]] · [[UC San Diego]] · [[ETH Zurich]] · [[MIT]] · [[Meta AI]] · [[Toyota Research Institute]] · [[Unitree G1]] · [[Open-H-Embodiment]]
- Concepts: [[Cross-Embodiment Generalization]] · [[Human Data]] · [[Teleoperation]] · [[Diffusion Policy]] · [[Imitation Learning]] · [[Robot Manipulation]] · [[Embodiment]] · [[Scaling Laws]] · [[Vision-Language-Action Model (VLA)]]
- [[DROID]]
- [[EgoVerse]]
- [[Egocentric Video]]
- [[Embodiment Gap]]

## Related sources

- [[RT-1 - Robotics Transformer for Real-World Control at Scale]] · [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] (OXE's RT-X is built directly on them)
- [[Diffusion Policy - Visuomotor Policy via Action Diffusion]] (used in DROID's policy experiments)
- [[LaST-HD - Latent Physical Reasoning from Human Data]] (another line of work on egocentric human data)
- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] · [[Topic-by-Topic Survey Suite]]

> For details, see the original: `source_path`.
