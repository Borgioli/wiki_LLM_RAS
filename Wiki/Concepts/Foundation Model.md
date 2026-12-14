---
type: concept
aliases:
  - Pretrained Foundation Model
  - FM
domains: [Robotics, LLM & Deep Learning]
tags:
  - concept
  - ml
  - paradigm
updated: 2026-08-03
sources: 15
---

A **Foundation Model** is a general-purpose deep learning model that is pretrained at large scale on massive, diverse data and can be transferred to a large number of downstream tasks through fine-tuning or zero-shot prompting. The term was formally introduced by Stanford HAI in 2021.

## Why It Matters

- **A unified paradigm**: In NLP (GPT, [[Large Language Model]]), vision (ViT, CLIP), and multimodal learning ([[RT-2]], [[Vision-Language-Action Model (VLA)]]), foundation models have replaced models hand-designed for single tasks, greatly reducing downstream development costs.
- **The embodied version**: [[Vision-Language-Action Model (VLA)]] models in robotics (such as [[OpenVLA]] and [[π₀ (pi-0)]]) and [[SurgFUTR]] in surgical AI are both extensions of foundation models into the physical world.
- **[[Scaling Laws]]**: The core driver of foundation models. The power-law relationships among parameter count, data volume, and compute mean that larger pretrained models keep improving on downstream tasks.
- **Emergent abilities**: When the scale is large enough, models exhibit abilities that were not explicitly trained during pretraining ([[Chain-of-Thought]] reasoning, [[Tool Use]], etc.).


## Prerequisites

- [[Scaling Laws]] → [[Self-Supervised Learning]] → (this concept)

The two prerequisites answer **why it is worth doing** and **how it is possible**, respectively: [[Scaling Laws]] show that piling on scale yields predictable returns, and [[Self-Supervised Learning]] shows where to get enough data to pile up (no labeling required). Without the former, a "large model" is merely engineering extravagance; without the latter, scale hits a wall at labeling cost. **The entire content of the term "foundation model" is that both of these hold at the same time.**

## Variants / Lineage

- **Language foundation models**: GPT series, [[Large Language Model]]
- **Vision-language foundation models**: CLIP, Flamingo
- **Embodied / robot foundation models**: [[Vision-Language-Action Model (VLA)]], [[GR00T N1]], [[π₀ (pi-0)]]
- **World models as foundation models**: [[World Model]], [[Genie]], [[Dreamer]]
- **Surgical AI foundation models**: [[SurgFUTR]], [[SurgWM (Surgical Vision World Model)]]

## vs. Adjacent Concepts

- **vs. [[World Model]]**: World models focus on predictive modeling of environment dynamics, whereas foundation models focus on cross-task transfer; the two overlap (a generative world model can itself be regarded as a foundation model).
- **vs. [[Imitation Learning]]**: IL is a common means of fine-tuning foundation models in robotics, not a foundation model itself.
- **vs. [[Scaling Laws]]**: Scaling Laws are the theoretical framework that explains where the capabilities of foundation models come from.

## Related

- [[Large Language Model]] — foundation model for the language domain
- [[Vision-Language-Action Model (VLA)]] — foundation model for the robotics domain
- [[Scaling Laws]] — the laws that drive foundation model performance
- [[Post-Training]] — the alignment/fine-tuning stage after foundation model pretraining
- [[Cross-Embodiment Generalization]] — the core generalization goal of robot foundation models
- [[Transformer]] — the mainstream backbone architecture of foundation models
- [[GR00T N1]] — robot foundation model released by NVIDIA
- [[π₀ (pi-0)]] — Physical Intelligence's robot foundation model
- [[SurgFUTR]] — surgical video foundation model
- [[Genie]] — world model foundation model
- [[Geometric Foundation Model (GFM)]] — a foundation model variant oriented toward geometric perception
- [[CLIP]]
- [[LLaVA]]
- [[Behavior Foundation Model (BFM)]]
- [[Human-Robot Collaboration (HRC)]]
- [[Segment Anything (SAM)]]
- [[Uncertainty Quantification]]
- [[VIMA]]
- [[Vision-Language Model (VLM)]]
- [[Voyager]]

## Appears in

- [[AI for Bio 9 Companies Research]]
- [[AI for Robotics 7 Companies Research]]
- [[Transformer - Attention Is All You Need]]

## Next

- [[Large Language Model]] -- the most mature instance of this paradigm, and also where the term comes from.
- [[Vision-Language Model (VLM)]] → [[Vision-Language-Action Model (VLA)]] -- two successive outward expansions, first to perception and then to action; all hopes on the robotics side rest on this path.
- [[Embodiment Gap]] -- the wall hit when expanding into the physical world: there are no motor commands in internet data.
