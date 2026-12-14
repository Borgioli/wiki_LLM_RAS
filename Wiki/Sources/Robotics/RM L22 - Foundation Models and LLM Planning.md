---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_22_foundation_models_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Foundation models for decision making (guest lecturer Boyuan Chen). The core question: how can unstructured human language instructions be mapped to structured algorithm calls that a robot can execute? LLMs provide common sense and task decomposition but lack awareness of "what is actually feasible in the current environment". SayCan's solution is a language prior × affordance scoring. The lecture closes by pointing out the limitations: LLMs only solve high-level planning, which is the easier part of robotics; force control, contact, sim-to-real and safety remain unsolved.

## Key Contributions / Claims
- **LLMs for robot planning**: Internet text encodes task decomposition knowledge about "how to do things"; the two major contributions are common-sense encoding + structured output generation.
- **Few-shot prompting / format constraints**: Rely on pattern copying to parse instructions into step lists, constrain outputs for easy Python parsing, and generate code that calls a skill library.
- **Open-vocabulary perception**: Use CLIP-style open-vocabulary detection in place of semantic maps with predefined categories, addressing the limitation of hard-coded objects in the original SayCan.
- **SayCan = language prior × affordance scoring**: $\text{score}(s_i)=\log P_{\text{LLM}}(s_i\mid\text{instr})+\log P_{\text{aff}}(s_i\mid o_t)$, summed in log space, then take the argmax; the affordance is a value function pretrained with RL.
- **Code-as-Policies / RT-2 / PaLM-E**: Code synthesis supports hierarchical composition; RT-2 tokenizes actions into discrete tokens and jointly fine-tunes a VLM into a VLA.
- **Limitations**: Action data is almost nonexistent on the internet (the biggest bottleneck); teleoperation is costly and generalizes narrowly; alternative paths = LLM-generated simulations/rewards, and video foundation models (UniPi) as world models.

## Involves
- Entities: [[SayCan]] · [[Russ Tedrake]] · [[World Model]] · [[Drake]]
- Concepts: [[Foundation Model]] · [[Large Language Model]] · [[Affordance]] · [[Vision-Language-Action Model (VLA)]] · [[Reinforcement Learning]]
- [[Value Function]]
- [[Vision-Language Model (VLM)]]

## Related sources
- Previous lecture: [[RM L21 - Parameter Estimation]] · Next lecture: [[RM L23 - Soft Robotics and Tactile Sensing]]
- VLA/BC predecessor: [[RM L18 - Visuomotor Policies and Behavior Cloning]]

> For details, see the original: `source_path`.
