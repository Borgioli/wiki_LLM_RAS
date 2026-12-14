---
type: concept
aliases: ["Learning for Robotics"]
domains: [Robotics, LLM & Deep Learning]
tags: ["robotics", "imitation-learning", "reinforcement-learning", "world-model"]
updated: 2026-06-04
sources: 2
---

# Robot Learning

**Robot learning**: a research field that uses machine learning methods (imitation learning, reinforcement learning, world models, etc.) to enable robots to autonomously acquire perception, planning, and manipulation skills. It is a core direction of [[Embodied Intelligence|embodied intelligence]].

Traditional robots rely on explicit programming and precise modeling; the goal of Robot Learning is to learn policies end-to-end from data in order to cope with the diversity and uncertainty of the real world.

## Why It Matters

- The complexity of the real physical world far exceeds what hand-crafted rules can describe
- Large-scale data ([[Human Data]], simulation) + powerful models (VLA, [[World Model]]) are driving robots out of controlled environments
- Surgical automation ([[STAR (Smart Tissue Autonomous Robot)]], [[SRT-H]]), home services, and industrial manipulation all depend on breakthroughs in this direction

## Variants/Lineage

| Direction | Representative Work |
|------|----------|
| [[Imitation Learning]] | Behavior cloning, [[ACT (Action Chunking with Transformers)]], [[Diffusion Policy]] |
| Reinforcement learning | [[Inverse Reinforcement Learning (IRL)]], GAIL |
| [[World Model]] | [[Dreamer]], [[Genie]], [[ManiGaussian]] |
| [[Vision-Language-Action Model (VLA)]] | [[RT-2]], [[OpenVLA]], [[GR00T N1]], [[π₀ (pi-0)]] |
| Sim-to-Real | [[Domain Randomization]], [[Sim-to-Real Transfer]], [[Isaac Sim]] |

## vs. Adjacent Concepts

- **vs. classical robotics**: classical methods rely on explicit models and control theory; Robot Learning learns implicitly from data, trading interpretability for generalization
- **vs. [[Embodied Intelligence]]**: Embodied Intelligence is a concept at a more philosophical/systems level; Robot Learning refers specifically to the technical approach of using ML algorithms to endow robots with skills
- **vs. Computer Vision / NLP**: beyond perception, Robot Learning also requires closed-loop action, and physical interaction is the core challenge

## Related

- [[Imitation Learning]]
- [[Inverse Reinforcement Learning (IRL)]]
- [[Diffusion Policy]]
- [[World Model]]
- [[Vision-Language-Action Model (VLA)]]
- [[Sim-to-Real Transfer]]
- [[Teleoperation]]
- [[Human Data]]
- [[Embodied Intelligence]]
- [[Sergey Levine]]
- [[Danfei Xu]]
- [[Tony Zhao]]
- [[Voyager]]

## Appears in

- [[WhynotTV 5 - Danfei Xu on Robot Learning and Human Data]]
