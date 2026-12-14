---
type: entity
category: system
aliases:
  - SayCan
domains:
  - Robotics
tags: []
updated: 2026-06-04
sources: 6
---

The first task planning system to combine a [[Large Language Model]] with robot [[Affordance]] functions, released by Google in 2022. It addresses the feasibility gap of "the LLM can say it, but the robot cannot do it".

## Key facts

- **Full title**: "Do As I Can, Not As I Say: Grounding Language in Robotic Affordances"; Google Research / Robotics at Google; published at CoRL 2022.
- **Core idea**: the LLM generates candidate skill sequences (a probability distribution) for a high-level task, the robot affordance function (affordance model) estimates the success probability of each skill (value function), and the two are scored jointly to select an executable plan.
- **Decomposition**: the LLM is responsible for *semantic plausibility* ("what should be done"), and the affordance model is responsible for *physical feasibility* ("whether it can be done") — the two are kept separate, not end-to-end.
- **Difference from [[RT-2]]**: SayCan is hierarchical (LLM planning + independent low-level policies), not end-to-end; RT-2 is an end-to-end VLA that needs no separate planner.
- **Historical significance**: marks the starting point of LLMs entering the robotics field; an early application of [[Chain-of-Thought]] to planning decomposition.
- **Limitations**: the affordance model still requires large amounts of task-specific training data; overall system latency is high, making it unsuitable for reactive tasks.
- **Follow-ups**: VLA systems such as [[RT-2]], [[OpenVLA]] and [[π₀ (pi-0)]] gradually merged planning and control into one; SayCan's hierarchical architecture remains a useful reference in fine manipulation scenarios.

## Related

- [[Large Language Model]] — the planning component of SayCan
- [[Affordance]] — the concept behind SayCan's physical feasibility estimation
- [[Vision-Language-Action Model (VLA)]] — the end-to-end unified direction that followed SayCan
- [[RT-2]] — a representative end-to-end VLA, replacing SayCan-style hierarchical planning
- [[Chain-of-Thought]] — the LLM reasoning approach used in task decomposition
- [[Embodied Intelligence]] — the core application scenario of SayCan
- [[Google DeepMind]] — releasing institution (Google Research)
- [[Robot Manipulation]] — main evaluation tasks (kitchen manipulation)
- [[Value Function]]

## Appears in

- [[RM L22 - Foundation Models and LLM Planning]] — language prior × affordance scoring
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
