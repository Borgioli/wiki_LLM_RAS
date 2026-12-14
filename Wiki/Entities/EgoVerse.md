---
type: entity
category: dataset
aliases: [EgoVerse, EgoVerse Dataset, EgoDB, Egocentric Human Dataset]
domains: [Robotics]
tags: [entity, dataset, human-data, egocentric, cross-embodiment]
updated: 2026-08-03
sources: 3
---
**EgoVerse** (*An Egocentric Human Dataset for Robot Learning from Around the World*, 2026) is a large-scale dataset and cloud-based "living dataset" infrastructure that treats **egocentric human demonstrations** as a first-class data source for robot learning. It was co-built by academic and industry partners including Georgia Tech, [[Stanford University]], [[UC San Diego]], [[ETH Zurich]], [[MIT]], and Meta Reality Labs ([[Meta AI]]).

## Key Facts

- **Scale**: 1362 hours, 79,692 episodes, 1965 tasks, 240 scenes, **2087 demonstrators**.
- **Three tiers of capture hardware**: Project Aria glasses (academic side, 75 g, with two monochrome SLAM cameras), custom industrial-grade wearable devices, and an iPhone-based head-mounted setup (1080p/30fps). Annotations include **21-keypoint bimanual hand pose + 6-DoF head pose + subtask-level language descriptions** (EgoVerse-I has dense language annotations at 1–2 second granularity).
- **Two subsets**: EgoVerse-A is controlled academic collection (six Flagship Tasks: object-in-container, cup-on-saucer, bag-grocery, fold-clothes, scoop-granular, sort-utensils); EgoVerse-I is a large-scale subset collected in the wild by industry partners. **EgoDB** is the cloud data management system that supports the "living dataset" concept.
- **The most critical experimental conclusion**: co-training on human data + robot data yields up to **+30%** both in-domain and OOD, but **positive scaling appears only when "aligned human-robot data" exists as an anchor**: pure human data cannot drive scaling on its own. This is the hardest qualifying condition on the [[Human Data]] optimism thesis.
- **The two kinds of diversity each govern one end**: **demonstrator diversity** dominates generalization to unseen embodiments, while **scene diversity** dominates generalization to unseen environments. The validation robots were dual ARX5, a custom shoulder-mounted bimanual system, and [[Unitree G1]] + Inspire dexterous hands.
- **Self-acknowledged limitations**: human-to-robot transfer still depends on alignment anchors; experiments mainly use offline MSE rather than robot rollouts; capture hardware is fragmented (Aria / phone / custom), and cross-hardware consistency remains to be verified.
- **Used downstream as a source of human hand video**: the human-to-robot synthesis pipeline of [[Qwen-RobotManip]] renders human hand demos from EgoDex / VITRA / EgoVerse onto 15 robot platforms, underpinning its "zero private data collection" claim about its corpus.
- **[[Danfei Xu]]**, in the [[WhynotTV 5 - Danfei Xu on Robot Learning and Human Data|WhynotTV interview]], treats open datasets such as EgoVerse as the concrete realization of his thesis that "human data is the internet corpus of robotics", and judges that data infrastructure is a moat in the short term but will tend toward commodity in the long term.

## Related

- [[Human Data]] · [[Egocentric Video]] · [[Embodiment Gap]]: the core concept triangle of this route
- [[DROID]] · [[Open X-Embodiment]]: the other two routes to filling the data gap (teleoperation on unified hardware / aggregating existing data)
- [[ARIO Dataset]] · [[Cross-Embodiment Generalization]] · [[Scaling Laws]] · [[Teleoperation]] · [[SLAM]]
- [[Danfei Xu]] · [[Qwen-RobotManip]] · [[Behavior Cloning]] · [[Imitation Learning]]

## Appears in

- [[Survey of Robotics Dataset Papers]]
- [[Qwen-RobotManip (paper)]]
- [[WhynotTV 5 - Danfei Xu on Robot Learning and Human Data]]
