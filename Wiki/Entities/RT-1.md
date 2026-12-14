---
type: entity
category: system
aliases:
  - RT-1
  - Robotics Transformer 1
  - RT1
domains:
  - Robotics
  - Surgery Robotics
tags: []
updated: 2026-07-22
sources: 8
---

The starting-point work of the [[Vision-Language-Action Model (VLA)]] line, released by [[Google DeepMind]] (Robotics at Google / Everyday Robots): the first policy to systematically bring the "big data + high-capacity Transformer" scaling paradigm to real robot control.

## Key facts

- **Full name**: Robotics Transformer 1; arXiv 2212.06817 (2022), later published at RSS 2023.
- **Scale**: a decoder-only [[Transformer]] with only 35M parameters; about 130,000 teleoperated demonstrations, 13 Everyday Robots, 700+ language instructions.
- **Four-part architecture**: FiLM-EfficientNet image tokenizer (early language fusion) → TokenLearner (81→8 token compression) → decoder-only Transformer → [[Action Tokenization]] (each of the 11 action dimensions discretized into 256 bins), cutting latency for 3 Hz real-time control.
- **Core conclusions**: seen 97% / unseen 76% zero-shot; the policy is a "data sponge" (it can absorb simulation data or data from other robots without losing performance, and even improves); **data diversity > data quantity**.
- **Standing**: the first cornerstone of the entire VLA lineage ([[RT-2]] → [[OpenVLA]] → [[π₀ (pi-0)]] → [[GR00T N1]] → surgical [[Cosmos-H-Surgical]]); its action tokenization is the pivot of "actions as tokens".
- **Limits**: pure imitation learning ([[Imitation Learning]]); the ceiling is the human demonstrator, and it does not discover entirely new behaviors.

## Related

- [[Vision-Language-Action Model (VLA)]] — RT-1 is the starting point of this lineage
- [[Action Tokenization]] — key design introduced by RT-1
- [[Transformer]] — backbone architecture
- [[Imitation Learning]] — training paradigm (behavioral cloning)
- [[RT-2]] — direct successor (welds action tokens into a large VLM)
- [[Open X-Embodiment]] — RT-1 data expanded into RT-X / OXE
- [[Google DeepMind]] — releasing organization
- [[Chelsea Finn]] · [[Sergey Levine]] — co-authors
- [[DROID]]
- [[SimplerEnv]]

## Appears in

- [[RT-1 - Robotics Transformer for Real-World Control at Scale]]
