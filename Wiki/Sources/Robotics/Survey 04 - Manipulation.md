---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/04_Manipulation]]"
authors:
venue:
date:
tags: [survey, manipulation, imitation-learning, benchmark, taxonomy]
updated: 2026-08-03
---

## TL;DR

The manipulation volume of the vault survey suite (original draft in English): it breaks down 9 manipulation surveys from 2025 one by one into "main contributions / key taxonomies / main findings", and closes with a cross-paper synthesis. The question it answers is not "how does a particular method work", but **which taxonomies the whole manipulation subfield currently uses to describe itself, and which bottlenecks all the surveys agree on**. Cross-paper conclusion: the paradigm has shifted wholesale from non-learning to learning, diffusion/flow matching has become the mainstream policy representation, and data and generalization are the two universally acknowledged bottlenecks.

## Key contributions / claims

- **[P0] Towards a Unified Understanding of Robot Manipulation** (Xi'an Jiaotong University / HKUST / Westlake University / Peking University, arXiv 2510.10903, 181 pages): the most comprehensive manipulation survey to date; a four-dimensional taxonomy of low-level control = learning strategy × input modeling × latent learning × policy learning; **the first dedicated taxonomy of bottlenecks** (data collection/utilization + generalization).
- **Behavior Foundation Model survey** (PolyU / CUHK, TPAMI): the first BFM survey on humanoid whole-body control, with the lineage model-based (MPC/WBOSC) → learning-based (DeepMimic/AMP) → BFM (Motivo/BFM-Zero/SONIC). Real-robot WBC success rate of 83%; **the largest humanoid dataset, Humanoid-X, has only 240K clips**, and scaling laws for BFMs remain uncharted.
- **A Step Toward World Models (Tongji University)**: lists the capabilities a complete world model should have (multimodal perception, spatiotemporal reasoning, interactivity, imagination, long horizon, counterfactuals, physics awareness, causality, memory); divides implementations into three classes (implicit LLM/VLM/VLA, latent dynamics RSSM/JEPA/MuZero, video generation U-Net/DiT). Conclusion: existing world models are far from accurately representing the real world.
- **Dexterous Manipulation through Imitation Learning** (IEEE): a systematic comparison of BC / IRL / GAIL / hierarchical IL / continual IL — **BC is the workhorse but fails at high DoF**, and diffusion models are the most promising for the multimodal action distributions of contact-rich tasks.
- **Interactive Imitation Learning survey** (KIT): human feedback is divided into Corrective (absolute actions / relative corrections) and Evaluative (preferences / reinforcement); it points out that **interactive IL is rarely applied to dexterous manipulation**, and that combining tactile feedback with VLM + dexterous hands is almost unexplored. Annual publications on dexterous manipulation grew from ~20 in 2004 to 120+ in 2024.
- **Generative AI in Robotic Manipulation** (CUHK/HKUST): a three-layer framework (Foundation data/reward generation → Intermediate language/vision/state generation → Policy grasp/trajectory generation); VAEs have the edge in inference efficiency for grasp generation, while diffusion has the edge in high-dimensional action spaces.
- **Cross-paper consensus (six bottlenecks)**: data cost and insufficient diversity, generalization across environments/tasks/embodiments, sim-to-real for contact-rich tasks, long horizons and error recovery, the exponential complexity of 20+ DoF action spaces, and **safety and robustness being chronically under-researched**.
- **Consensus trends**: foundation models (VLA / BFM) are converging as the dominant paradigm; low-cost teleoperation (ALOHA, [[UMI]], DexCap) is democratizing data collection; humanoid and whole-body manipulation are growing rapidly. Benchmark list: MetaWorld / RLBench / CALVIN / ManiSkill / [[LIBERO]] / SimplerEnv / BEHAVIOR-1K / RoboCasa / Genesis; datasets: [[Open X-Embodiment]] (1.4M episodes, 22 embodiments) / DROID (76K) / BridgeData V2 (60K) / RT-1 (130K).

## Involves

- Entities: [[Open X-Embodiment]] · [[LIBERO]] · [[UMI]] · [[RT-1]] · [[OpenVLA]]
- Concepts: [[Robot Manipulation]] · [[Dexterous Manipulation]] · [[Imitation Learning]] · [[Behavior Cloning]] · [[Inverse Reinforcement Learning (IRL)]] · [[Diffusion Policy]] · [[Flow Matching]] · [[World Model]] · [[Humanoid Robotics]] · [[Sim-to-Real Transfer]] · [[Generative AI]] · [[Vision-Language-Action Model (VLA)]] · [[Tactile Sensing]] · [[Partially Observable MDP (POMDP)]]
- [[Behavior Foundation Model (BFM)]]
- [[CALVIN]]
- [[DROID]]
- [[ManiSkill]]
- [[SimplerEnv]]
- [[Whole-Body Control (WBC)]]

## Related sources

- Overview within the same suite: [[Survey 10 - Cross-Paper Synthesis]] · [[Topic-by-Topic Survey Suite]]
- Single-paper deep dives: [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] (in-depth card for the P0 paper in this volume) · [[Comprehensive Survey of World Models for Embodied AI]]
- Adjacent topics: [[Survey of Human Data Transfer in Dexterous Manipulation]] · [[Survey of VLA Papers]]

> For details, see the original: `source_path`.
