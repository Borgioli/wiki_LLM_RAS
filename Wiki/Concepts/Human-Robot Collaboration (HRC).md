---
type: concept
aliases: [Human-Machine Collaboration, Human-Robot Teaming, Collaborative Robots, Human-Robot Collaboration, HRC]
domains: [Robotics, Surgery Robotics]
tags: [concept, hri, manufacturing, safety, foundation-model]
updated: 2026-11-02
sources: 5
---
**Human-Robot Collaboration (HRC)** refers to humans and robots working simultaneously in a **shared workspace with shared task goals**, as distinct from traditional industrial automation that runs fixed trajectories inside safety fences. It is at once a control/safety problem and an intent-understanding problem.

## Why It Matters

- **It determines the hardware form factor**: it is precisely because robots must coexist with people that the collaborative arm (cobot) class exists. [[Franka Panda]], iiwa and UR can **sense and respond to contact**, whereas industrial arms pursue ±0.02mm accuracy but fault and stop on any unexpected contact. **Without the HRC constraint**, [[Force Control]] / impedance control would be unnecessary on the production line, and the open "bring your own" (BYOH) end-effector ecosystem would not have emerged.
- **It is the touchstone for foundation models entering industry, and so far the verdict is sobering**. Rrapi et al. (University of Udine, 2026, RCIM) analyzed 150 papers on HRC + foundation models in manufacturing: publications in this direction have grown by **140%** since 2023, but **the vast majority of real HRC systems still use classical methods**. Academic excitement is running ahead of industrial adoption, and the case studies are concentrated in lab demonstrations.
- **Quantitative profile** (same survey): among [[Large Language Model]] usage, GPT-4 accounts for **39.89%**, GPT-3.5 for 26.56% and LLaMA for 16.67%; inputs are mainly visual (54%: images 42.67% / 3D scans 15.33% / video 9.33%), with natural language at 30.67%, and language inputs are classified according to **speech act theory** into five categories: commands / instructions / requests / assertions / questions. The core warning is that **dependence on proprietary models** raises safety, reliability and long-term availability problems in industrial settings (see also [[AI Safety]] / [[Uncertainty Quantification]]).
- **Why RL lags here**: real human data is expensive, human models do not transfer, and safety is hard to guarantee with RL + real humans. This is the direct reason the DRL survey gives HRI-type tasks a low maturity score.

## Variants / Taxonomy

- Rrapi's five-layer framework: perception → scene understanding (object perception / gesture recognition; knowledge graphs / flowcharts / scene graphs) → reasoning and action planning (optimization / LLM / control learning / logic / probability) → HRC implementation (manipulator / mobile / dual-arm / humanoid; verbal is the most common, then non-verbal, GUI, supervised HRI) → resources.
- The DRL survey's three-way split: **collaborative pHRI** (packaging, handover, both of which require learning a human model first) · **non-collaborative pHRI** (social navigation, parallel coexistence, which are easier because human behavior is independent of the robot) · **shared autonomy** (Reddy'18 quadrotor perching, Schaff'20 using [[Residual Reinforcement Learning]] to satisfy constraints, Nair'22 language-conditioned offline RL).

## vs.

- **vs. HRI (Human-Robot Interaction)**: HRC additionally requires **shared task goals**. "Coexisting without colliding", as in social navigation, belongs to HRI / non-collaborative pHRI, not HRC. It is in fact simpler, because human behavior can be treated as an exogenous process independent of the robot.
- **vs. [[Teleoperation]]**: in teleoperation the human is the controller and the robot is the actuator, authority is one-way and the robot is not autonomous; in HRC both are autonomous and advance the same task in parallel. Shared autonomy is the continuous transition between the two.
- **vs. [[Imitation Learning]]**: IL treats the human as an **offline data source**; HRC treats the human as **part of the runtime environment**. Humans react to the robot's actions and the distribution changes with the policy, which is the root cause of safety and sample efficiency becoming hard at the same time.

## Related

- [[Franka Panda]] · [[Force Control]] · [[Robot Manipulation]] · [[Humanoid Robotics]]
- [[Large Language Model]] · [[Foundation Model]] · [[Vision-Language-Action Model (VLA)]]
- [[Residual Reinforcement Learning]] · [[Reinforcement Learning]] · [[AI Safety]] · [[Uncertainty Quantification]]
- [[Compliance]]

## Appears in

- [[Survey 09 - Collaborative Robots and Foundation Models]] - Rrapi 2026's analysis of 150 HRC papers
- [[RM L02 - Robot Hardware and Motor Control]] - the hardware divide between industrial arms and collaborative arms
- [[Survey of Real-World DRL Robotics Successes]] - maturity assessment of pHRI / shared autonomy
- [[Sensory Glove-Based Surgical Robot User Interface]] - one motivation for an open console is to **let the lead surgeon out of the box** and remove their physical isolation from the team; the cost is the lack of ergonomic support (NASA-TLX 40.6 vs 26.1)
- [[SimRetract - Zero-Shot Sim-to-Real Retractor Take-Over]] - a collaborative pHRI handover in surgery: the robot takes over a **load-bearing** retractor from the lead surgeon and is required not to disturb the state the surgeon has set while taking over (success = the surgical field is preserved after release, not merely grasping it). The timing of the take-over is currently decided entirely by the lead surgeon, and the robot approaches passively
