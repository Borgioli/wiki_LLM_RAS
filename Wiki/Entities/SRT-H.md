---
type: entity
category: system
aliases:
  - SRT-H
domains:
  - Surgery Robotics
tags:
  - imitation-learning
  - hierarchical-policy
  - cholecystectomy
  - language-conditioned
updated: 2026-11-08
sources: 14
---

SRT-H is a hierarchical language-conditioned surgical robot system published by Kim et al. in *Science Robotics* 2025, which performed an ex vivo laparoscopic cholecystectomy task on the [[dVRK (da Vinci Research Kit)]] platform with an 8/8 success rate. Its core contribution is to decouple high-level language instructions from a low-level visuomotor policy (a language-conditioned Transformer trained with L1 behavior cloning that outputs hybrid-relative action chunks), overcoming the [[Covariate Shift]] problem in long-horizon surgical tasks through [[Action Chunking]] and hierarchical [[Imitation Learning]].

## Key facts

- **Publication**: Kim et al. ([[Axel Krieger]] group, [[Johns Hopkins University]]), *Science Robotics* 2025
- **Platform**: [[dVRK (da Vinci Research Kit)]]
- **Task**: ex vivo laparoscopic cholecystectomy, 8/8 successful
- **Architecture**: high-level policy (Swin-T + Transformer decoder, outputs a task instruction or corrective instruction every 3 s) + low-level policy (EfficientNet-B3 + FiLM + Transformer decoder, L1 behavior cloning, chunk of 60 steps = 2 s, [[Relative Action Formulation|hybrid-relative]] actions)
  - ⚠️ Corrected on 2026-11-08 against the original paper (p.19–20): this page previously recorded the low level incorrectly as a [[Diffusion Policy]]. For the paper source card, see [[SRT-H (paper)]].
- **Key techniques**: [[Action Chunking]], hierarchical [[Imitation Learning]], language-conditioned segmented planning
- **Data**: expert teleoperation demonstrations, no manual reward annotation required
- **Significance**: validated the feasibility of the [[Vision-Language-Action Model (VLA)]] approach on a real surgical robot

> ℹ️ **Task scope**: 8/8 refers to the **clipping + cutting phase of cholecystectomy** (phase level), completed on 8 ex vivo porcine gallbladders, not an entire cholecystectomy. The conditions were no perfusion, no adhesions, no inflammation, and no anatomical variation (limitations as restated from the original paper by the [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)|J Robot Surg 2026 review]]). That review classifies it as **L3 (conditional autonomy, phase level)** and argues that two points matter more than the success rate: **language as the interface between planning and execution**, which makes intent readable to a supervisor and verbally correctable; and **error recovery as an explicit design goal**. The accompanying dataset, ImitateCholec, has 18,000+ demonstrations from 34 ex vivo cholecystectomies, divided into 17 tasks, with recovery maneuvers deliberately included.

> ℹ️ **Note the protocol differences when citing success rates** (recorded 2026-07-28): the **8/8** on this page comes from the original SRT-H paper (ex vivo cholecystectomy). When [[Cosmos-Surg-dVRK]] evaluated SRT-H as a policy, however, it reported **7 real-robot successes out of 9 trials in total across 3 cholecystectomy subtasks × 3 repetitions** (8 successes in simulation). The two use **different protocols** (complete procedure vs. individual subtasks, different numbers of trials) and do not contradict each other, but the statement "SRT-H has a 100% success rate" should not be used outside the context of the original paper.

## Related

- [[dVRK (da Vinci Research Kit)]] — execution platform
- [[Relative Action Formulation]] — the low level reuses SRT's hybrid-relative action representation
- [[DAgger - Imitation Learning via Dataset Aggregation|DAgger]] — HL DAgger, in which only the high-level language labels are corrected
- [[Action Chunking]] — temporal chunking technique that reduces compounding error
- [[Imitation Learning]] — core learning paradigm
- [[Covariate Shift]] — core challenge of long-horizon tasks
- [[STAR (Smart Tissue Autonomous Robot)]] — earlier autonomous surgery system from the same institution, JHU (STAR → SRT-H lineage)
- [[Cosmos-H-Surgical]] — comparison system in the same field that uses synthetic data augmentation
- [[ORBIT-Surgical]] — surgical benchmark in the same field
- [[Vision-Language-Action Model (VLA)]]
- [[Human Data]]
- [[Cholecystectomy]]

## Appears in

- [[GAIL - Generative Adversarial Imitation Learning]]
- [[Lit Review - Autonomous Surgery Robotics]]
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — takes the assumption made by default in high-level planners such as SRT-H, that "trajectories can be reliably executed", as an open problem to be solved, and focuses on the low-level tracking controller beneath them
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] — named as the paradigm that AROPN **deliberately does not adopt**: end-to-end imitation learning relies on error detection and correction, whereas tumor margin errors are unobservable and irreversible intraoperatively, so an FSM + one human approval per cutting plan is used instead
- [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]] — classifies it as L3 (phase level) and states the limits of the task scope (ex vivo, one phase, no perfusion/adhesions/inflammation)
- [[Surgical Robot Transformer (SRT)]] — direct predecessor: source of the hybrid-relative action representation and the wrist camera configuration
- [[SRT-H (paper)]] — paper source card (close reading of the full text): architecture, ablations, data tables, and disagreement over the autonomy level
