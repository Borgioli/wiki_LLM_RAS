---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/05_Locomotion]]"
authors: 
venue: 
date: 
tags: [survey, locomotion, humanoid, foundation-model, industrial-robotics]
updated: 2026-08-03
---

## TL;DR

Volume 5 of the vault's survey suite (original manuscript in English), which reads together three external surveys on humanoids and locomotion: a 30-year **algorithm-level** retrospective by Gu et al., a **deployment-level** industrial readiness assessment by Kube et al., and a **concept-level** paradigm treatise on humanoid AI by Cao. Where the three converge: **foundation models are the common thread running through all three levels, but none of the levels considers them ready** — the algorithm level uses them only for high-level planning, the industrial level quantifies their maturity as "limited and uneven", and the concept level treats them as a necessary but not sufficient condition for reaching "human-level".

## Key Contributions / Claims

- **Gu et al. (Georgia Tech / USC / TU Munich / [[Google DeepMind]] / [[Stanford University]] / [[NVIDIA]] / CMU and others, arXiv 2025-04)**: a 30-year retrospective of model-based methods for humanoid loco-manipulation (contact planning / motion planning / whole-body control) + an assessment of learning-based methods (RL / IL) + an assessment of the degree of foundation model integration, and it singles out **whole-body tactile sensing** as an emerging but severely underrated direction.
- **The judgment of Gu et al.**: optimization-based whole-body control (WBC) has, after 30 years, remained the low-level controller of choice, but compute becomes strained under complex contact; sim-to-real for RL performs excellently in locomotion but still has a gap in fine manipulation; **Contact-Implicit Trajectory Optimization (CITO)** plans contact, forces and motion simultaneously but is computationally expensive.
- **The Cost of Transport figure**: humanoid robots have a COT > 0.7, while humans have a COT = 0.2 — an energy efficiency gap of more than 3x, which is this survey's most solid quantitative conclusion.
- **Kube et al. (Siemens AG / U. Wuppertal, arXiv 2026-03)**: proposes a 5-level hierarchy of robot control (Predefined → Reactive → Specialised → Foundational → Generalist), uses an automated pipeline to collect 1,025 publications / 341 models, establishes **149 assessment criteria**, and makes 48,276 criterion-level judgments on 324 manipulation-capable RFMs.
- **The judgment of Kube et al.**: the industrial maturity of RFMs is "limited and uneven"; of the 55 surveys analyzed, **only 2 (3.6%) have an explicit industrial perspective**, revealing a structural disconnect between academia and industry; collaborative arms (median 6 DOF / 5.5 kg payload / 0.25 kW) are well suited to RFM integration but are compute-constrained, with the NVIDIA Orin AGX 32GB being the best choice at the edge; **progress depends on safety, real-time capability, robust perception and integration cost, not on benchmark scores**.
- **Cao (Macquarie University, ACM Computing Surveys Vol. 58, 2025)**: a three-stage humanization paradigm (human-looking → human-like → human-level), a six-stage evolutionary framework, 13 functional specifications + 4 non-functional specifications, and the proposal of the "humanoid humanity dilemma".
- **Cao's judgment**: about 30 humanoid robots are on sale, but none achieves true humaneness; market forecasts put 2035 at USD 38–243 billion (CAGR 13.8–50%); GenAI is pushing VLA toward VLE (Vision-Language-**Emotion**) and VLB (Vision-Language-**Behavior**).
- **Complementary facets of the three papers**: algorithm/system/concept levels × bipedal humanoids/collaborative arms/the full spectrum × narrative review/systematic assessment/conceptual taxonomy; the shared gaps are end-to-end humanoid loco-manipulation foundation models, whole-body tactile sensing, industrial-grade safety guarantees for learned controllers, and non-functional specifications and ethical frameworks.

## Related Entities and Concepts

- Entities: [[Google DeepMind]] · [[NVIDIA]] · [[Stanford University]] · [[Unitree]] · [[ANYmal]]
- Concepts: [[Locomotion]] · [[Humanoid Robotics]] · [[Tactile Sensing]] · [[Foundation Model]] · [[Model Predictive Control (MPC)]] · [[Trajectory Optimization]] · [[Contact Mechanics]] · [[Sim-to-Real Transfer]] · [[Reinforcement Learning]] · [[Imitation Learning]]
- [[Behavior Foundation Model (BFM)]]
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[Whole-Body Control (WBC)]]

## Related sources

- Master card for the same suite: [[Topic-by-Topic Survey Suite]] (this volume corresponds to its 05_Locomotion entry)
- [[The Humanoid 100 (Morgan Stanley)]] (an industry-side supply chain perspective, to be cross-referenced with Cao's market forecasts)
- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (a concrete instance of the kind of "humanoid foundation model" that all three papers point to)

> For details, see the original: `source_path`.
