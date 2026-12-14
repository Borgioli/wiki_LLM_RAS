---
type: entity
category: lab
aliases:
  - Google DeepMind
  - Google DeepMind Robotics
  - DeepMind
  - Google Brain
  - Google Research
domains:
  - Robotics
  - Interview Prep
tags: []
updated: 2026-11-30
sources: 21
---

Google's AI research organization (formed in 2023 by merging Google Brain and the original DeepMind), and the lead institution behind RT-1/[[RT-2]]/RT-H/RT-X, [[Open X-Embodiment]], [[Genie]], [[WaveNet]], [[AlphaFold]] and other series of work.

## Key facts

- **Robotics series**:
  - **RT-1**: the first large-scale Transformer robot policy (2022).
  - **[[RT-2]]**: Vision-Language-Action, combining PaLM-E with robot control, marking the maturation of the [[Vision-Language-Action Model (VLA)]] paradigm.
  - **[[Open X-Embodiment]]**: in collaboration with [[Sergey Levine]] (Berkeley) and others, a cross-robot training set pooling data from 22 institutions, advancing [[Cross-Embodiment Generalization]].
- **World models**: **[[Genie]]**: learns interactive worlds from unlabeled video and supports generation conditioned on arbitrary actions; it is a representative work in the [[World Model]] direction.
- **Scientific AI**: pioneering work such as **[[AlphaFold]]** (protein structure prediction) and **[[WaveNet]]** (speech generation), demonstrating the cross-domain impact of DL.
- **People**: [[Demis Hassabis]] is co-CEO; [[Jiayi Weng]] (Lilian Weng) was at OpenAI rather than DeepMind, but interacted closely with DeepMind.
- **vs. [[OpenAI]]**: DeepMind places more emphasis on fundamental scientific research and safety; OpenAI places more emphasis on productized deployment and RLHF scaling.

## Related

- [[RT-2]] — landmark VLA work
- [[Open X-Embodiment]] — cross-robot dataset
- [[Genie]] — representative world model work
- [[AlphaFold]] — landmark achievement in scientific AI
- [[WaveNet]] — early work on generative models
- [[Sergey Levine]] — Open X-Embodiment collaborator
- [[Demis Hassabis]] — co-CEO
- [[Vision-Language-Action Model (VLA)]] — core research direction
- [[Cross-Embodiment Generalization]] — a direction it primarily champions
- [[World Model]] — the paradigm embodied by Genie
- [[OpenAI]] — competitor/reference organization
- [[Physical Intelligence]] — spin-off startup
- [[AI Co-Scientist]]
- [[Med-PaLM]]
- [[TPU]]
- [[Vivek Natarajan]]

## Appears in

- [[World Models (Ha & Schmidhuber)]] (David Ha was at Google Brain at the time)
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] (Hafner et al., Google Brain/DeepMind)
- [[DreamerV3 - Mastering Diverse Domains through World Models]] (Hafner et al., DeepMind)
- [[Genie - Generative Interactive Environments]] (ICML 2024 Best Paper)
- [[Transformer - Attention Is All You Need]]
- [[Claude Plays Robotics]] (Gemini 3.1 as a comparison model; [[MuJoCo]] was open-sourced by DeepMind)
- [[A Fix for Softmax and Cross-Entropy]] — Barron / Gnanapragasam / Tschannen: two floating-point bugs in softmax and cross-entropy (Collapse / Cancellation) and their fixes
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — Herrmann / Sun et al.: pointmaps for dynamic scenes + global optimization over video (ICLR 2025)
