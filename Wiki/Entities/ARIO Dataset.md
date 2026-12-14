---
type: entity
category: dataset
aliases: [ARIO, ARIO Data Standard, ARIO Dataset]
domains: [Robotics]
tags: [entity, dataset, embodied-ai, data-standard, cross-embodiment]
updated: 2026-08-03
sources: 1
---
**ARIO Dataset** is a **unified embodied data specification** proposed by the embodied AI survey on "aligning cyber space with the physical world" (Yang Liu, Weixing Chen, et al., IEEE/ASME Transactions on Mechatronics, 2025). It is positioned not as yet another dataset, but as a **standard** that allows embodied data collected by different institutions to be described in a single format.

## Key Facts

- Scale: about **3 million episodes / 258 series / 321,064 tasks**.
- Unusual origin: it was proposed by a **survey** rather than by a standalone dataset paper. The body of the survey breaks embodied AI down into four research axes: embodied perception / embodied interaction / embodied agents / [[Sim-to-Real Transfer|Sim-to-Real]]. ARIO is its prescription for the "data" link.
- The diagnosis it targets is the bottleneck the survey repeatedly names: **high-quality robot data is still the sticking point for the whole field** (`High-quality robotic datasets remain a bottleneck`). The same survey also points out that models commonly overfit to simulation and fail under real sensor noise, and that unified evaluation benchmarks are also lacking.
- Orthogonal to the three mainstream routes for filling the data gap: [[Open X-Embodiment]] aggregates existing datasets, [[DROID]] does distributed teleoperation on unified hardware, and [[EgoVerse]] uses first-person human demonstrations; ARIO deals with the layer of format conventions that **they all lack**.
- Currently the only mention in the vault is in [[Survey 08 - Evaluation and Perception]], with no standalone deep-reading card; there is no evidence yet on whether its adoption is stronger or weaker than that of the [[Open X-Embodiment]] RLDS ecosystem.

## Related

- [[Open X-Embodiment]] · [[DROID]] · [[EgoVerse]] - three routes for filling the data gap, with ARIO as the format layer on top of them
- [[Cross-Embodiment Generalization]] · [[Embodiment]] - what a unified specification has to solve is precisely the incommensurability of heterogeneous embodiments
- [[Embodied Intelligence]] · [[Robot Manipulation]] · [[Agent Evaluation]]
- [[Isaac Sim]] · [[MuJoCo]] - the simulator lineage compiled by the same survey

## Appears in

- [[Survey 08 - Evaluation and Perception]]
