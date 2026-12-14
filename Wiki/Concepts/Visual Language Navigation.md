---
type: concept
aliases:
  - VLN
  - Vision-and-Language Navigation
domains: [Robotics, LLM & Deep Learning]
tags:
  - concept
  - navigation
  - VLN
  - embodied
  - language-grounding
updated: 2026-06-04
sources: 5
---

# Visual Language Navigation

Visual Language Navigation (VLN) is a task paradigm in which an agent, operating in a real or simulated visual environment, completes path navigation according to natural language instructions (e.g., "go forward along the corridor and turn left at the second door into the kitchen"). The agent must simultaneously understand the language instruction, perceive the visual scene, and align the two to make sequential decisions.

## Why It Matters

- It is a core benchmark of [[Embodied Intelligence]], tightly binding language understanding to visual perception and sequential decision-making.
- It has driven the application of vision-language pretrained models in embodied settings and has a strong research overlap with [[Vision-Language-Action Model (VLA)]].
- Real-world deployment scenarios: home service robots, warehouse navigation, assistive devices for people with disabilities.

## Variants/Lineage

- **R2R (Room-to-Room)**: the most classic benchmark, indoor panorama navigation.
- **REVERIE**: remote instructions + object manipulation goals.
- **touchdown**: street-view (Google Street View) navigation.
- **VLN-BERT / HAMT**: representative Transformer-based model families.
- **Continuous VLN (VLN-CE)**: navigation in a continuous action space (rather than a discrete node graph), closer to real robots.
- **Navigation foundation models**: [[NavFoM]] and [[Qwen-RobotNav]] ([[Qwen Team]]) unify VLN / PointNav / ObjNav / Tracking / driving into a single scalable backbone; RobotNav reaches 76.5% SR on VLN-CE RxR.

## vs. Adjacent Concepts

| Concept | Difference |
|---|---|
| [[Embodied Intelligence]] | Parent concept; VLN is one of its core subtasks |
| [[Affordance]] | Focuses on "what can be done with an object", whereas VLN focuses on "where to go" |
| [[Agent Loop]] | VLN is a concrete instantiation of the agent loop |
| [[Robot Manipulation]] | Manipulation ≠ navigation, but the two are often combined in embodied tasks |

## Related

- [[Embodied Intelligence]]
- [[Vision-Language-Action Model (VLA)]]
- [[Affordance]]
- [[Agent Loop]]
- [[Large Language Model]]
- [[Transformer]]
- [[Imitation Learning]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[Qwen-RobotNav (paper)]] (VLN unified into an 8-waypoint navigation foundation model) · [[Qwen-RobotWorld (paper)]] (VLNVerse navigation generation)
- [[Topic-by-Topic Survey Suite]]
