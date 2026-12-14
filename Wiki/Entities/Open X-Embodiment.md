---
type: entity
category: dataset
aliases:
  - Open X-Embodiment
  - RT-X
  - OXE
domains:
  - Robotics
  - Interview Prep
tags: []
updated: 2026-10-16
sources: 19
---

A large-scale cross-robot dataset led by [[Google DeepMind]] and jointly released by 22 institutions. It contains 1.4 million manipulation trajectories from 22 different robot embodiments and is the core benchmark dataset for validating [[Cross-Embodiment Generalization]].

## Key facts

- **Scale**: ~1.4M episodes, 22 robot embodiments (xArm / Franka / WidowX / bimanual ALOHA, etc.), covering many settings such as kitchens, offices and factories.
- **Release**: Joint release by Google DeepMind + 22 universities/institutions; the paper was published as a CoRL 2023 Oral.
- **RT-X models**: RT-1-X and RT-2-X were released at the same time. Trained on OXE, they verified that cross-embodiment data can improve single-embodiment performance (positive transfer).
- **Format**: Open X-Embodiment standardized on the RLDS (Reinforcement Learning Dataset) format, which is compatible with TensorFlow Datasets and greatly lowers the barrier to merging data from multiple sources.
- **Significance of the contribution**: Analogous to what ImageNet meant for vision -- it provides unified, large-scale pretraining data for robot manipulation and drives research on [[Cross-Embodiment Generalization]].
- **[[OpenVLA]]** uses a 970k subset of OXE as its main training data and is one of the best-known downstream users of OXE.
- **Limitations**: Uneven data quality (collection standards differ greatly across institutions); specialized embodiments such as surgical robots are lacking.
- **Related**: [[MimicGen]] provides synthetic data as a supplement; OXE's real data and synthetic data complement each other.

## Related

- [[Cross-Embodiment Generalization]] — the core scientific goal of OXE
- [[Vision-Language-Action Model (VLA)]] — OXE is the dataset of first choice for training VLAs
- [[RT-2]] — the data collection for its predecessor RT-1 gave rise to the OXE idea
- [[OpenVLA]] — the best-known downstream application of OXE
- [[π₀ (pi-0)]] — trained on mixed cross-embodiment data (an OXE subset)
- [[GR00T N1]] — built its humanoid data with reference to the OXE standard
- [[MimicGen]] — the synthetic data supplementation direction
- [[Imitation Learning]] — all data in OXE are demonstration trajectories
- [[Google DeepMind]] — lead institution
- [[Stanford University]] — one of the co-releasing institutions (ALOHA/ACT data contribution)
- [[ACT (Action Chunking with Transformers)]] — source of the ALOHA data contribution
- [[ARIO Dataset]]
- [[CALVIN]]
- [[DROID]]
- [[EgoVerse]]
- [[Embodiment Gap]]
- [[SimplerEnv]]
- [[VIMA]]

## Appears in

- [[Qwen-RobotManip (paper)]] (one of the pretraining data sources)
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[RoboJEPA (Scaling Robotic Latent World Models)]] -- the block that **contributes the most episodes** to the RoboJEPA training mix: it takes 9 of its subsets (RT-1 / Bridge / Bridge V2 / QT-Opt / MT-Opt / RoboNet / Language-Table / BC-Z / FMB), totaling **2.4265M episodes**, 4,298 video hours, 2,677 action hours and 8 platforms. ⚠️ The authors state that "what is reported is the scale we were able to collect and verify, which may be smaller than the figures reported in the original papers".
- [[VPP2]] — one of the single-arm robot training corpora
