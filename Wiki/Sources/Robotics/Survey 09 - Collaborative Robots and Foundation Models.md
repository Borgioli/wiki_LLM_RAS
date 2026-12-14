---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/09_Others]]"
authors: 
venue: 
date: 
tags: [survey, foundation-model, llm-for-robotics, human-robot-collaboration]
updated: 2026-08-03
---

## TL;DR

The "Others" volume (English original) of the vault's topic-by-topic survey suite, collecting three surveys on **foundation models/LLMs entering robotics**, spanning 2023→2026. Lined up on a timeline, they happen to form an argument: Firoozi 2023 says foundation models are promising but hampered by data scarcity; Zeng 2025 says VLAs have exploded and LLMs have become the "brain" of robots; Rrapi 2026 uses 150 industrial HRC papers to pour cold water on this -- **the vast majority of real human-robot collaboration systems still use classical methods**, and academic excitement is running ahead of industrial adoption.

## Key Contributions / Claims

- **Rrapi et al. (University of Udine, 2026, RCIM)**: analyzes 150 papers on manufacturing HRC + foundation models; publication volume in this direction has grown by **140%** since 2023. The framework covers five layers: perception, scene understanding, reasoning and planning, HRC implementation, and resources.
- **Rrapi's quantitative profile**: GPT-4 accounts for **39.89%** of foundation model use in HRC, GPT-3.5 26.56%, [[LLaMA]] 16.67%; inputs are predominantly visual (54%, of which images 42.67%, 3D scans 15.33%, video 9.33%), with natural language at 30.67%. Natural language inputs are divided according to **speech act theory** into five categories: commands/instructions/requests/assertions/questions.
- **Rrapi's core warning**: **dependence on proprietary models** such as GPT raises safety, reliability and long-term availability problems in industrial settings; moreover, the case studies are concentrated in laboratory demonstrations, and real industrial deployment cases are limited (coverage period 2020.1–2024.12).
- **Zeng et al. (Jinan University / UIC, 2025)**: a comprehensive survey of LLMs across four stages (control, perception, decision-making, path planning), with evolution tables for VLA / VLN / Agent models (including date, parameter count, capabilities). VLA lineage: [[RT-1]] (2022.12) → [[OpenVLA]] → [[π₀ (pi-0)]] → AutoVLA / SmolVLA / WorldVLA (2025).
- Two other judgments from Zeng: [[Chain-of-Thought]] reasoning is effective for robot task planning; multi-agent systems can carry out complex collaboration, but coordination becomes difficult at scale. On the limitations side, it emphasizes compute requirements and the risk of LLM hallucination.
- **Firoozi et al. (Stanford / Princeton / UT Austin / [[NVIDIA]] / [[Google DeepMind]], 2023)**: the earliest systematic survey. It divides policy learning into language-conditioned imitation learning (CLIPort, PerAct), language-assisted RL, and language-image goal-conditioned value learning (R3M, [[SayCan]], VoxPoser); high-level planning takes the code generation route (ProgPrompt, Code-as-Policies).
- **Firoozi breaks data scarcity down into 6 sub-problems** (little robot data, domain gap, annotation cost, task diversity, embodiment diversity, environment diversity), and points out that **uncertainty quantification** (instance-level / distribution-level / calibration) is necessary for safe deployment yet almost nobody does it -- of the three surveys' points, this is the gap least filled by subsequent work.
- **Time-stamp limitations of this volume**: Firoozi predates the VLA explosion, does not cover pi-0 / OpenVLA or efficiency methods, and also predates the data scaling of [[Open X-Embodiment]] / DROID.
- **Five recurring themes**: LLMs as the robot brain, data scarcity (raised by Firoozi → partially alleviated by OXE/DROID → still insufficient for industry), the adoption gap between industry and academia, safety and reliability (hallucination/jailbreaking/unpredictable behavior), and proprietary model risk.

## Involves

- Entities: [[RT-1]] · [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)]] · [[SayCan]] · [[CLIP]] · [[LLaMA]] · [[Open X-Embodiment]] · [[NVIDIA]] · [[Google DeepMind]] · [[Stanford University]] · [[OpenAI]]
- Concepts: [[Foundation Model]] · [[Large Language Model]] · [[Vision-Language-Action Model (VLA)]] · [[Visual Language Navigation]] · [[Imitation Learning]] · [[Chain-of-Thought]] · [[Affordance]] · [[Hallucination]] · [[Multi-Agent]] · [[Cross-Embodiment Generalization]]
- [[DROID]]
- [[Human-Robot Collaboration (HRC)]]
- [[Uncertainty Quantification]]

## Related sources

- Same suite: [[Topic-by-Topic Survey Suite]] (Chinese-language overview) · [[Survey 03 - World Models]]
- [[RM L22 - Foundation Models and LLM Planning]] (the course lecture notes' perspective on the same topic)
- [[VLA Model Survey - An Action Tokenization Perspective]] · [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[Survey of Robotics Dataset Papers]] (subsequent solutions to the data scarcity Firoozi describes)

> For details see the original text: `source_path`.
