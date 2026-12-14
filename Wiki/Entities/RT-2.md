---
type: entity
category: system
aliases:
  - RT-2
domains:
  - Robotics
  - Surgery Robotics
tags: []
updated: 2026-07-22
sources: 13
---

A milestone [[Vision-Language-Action Model (VLA)]] released by [[Google DeepMind]]. It was the first to demonstrate that a vision-language backbone (VLM) pretrained on large-scale web data can be directly fine-tuned end-to-end for robot control, pioneering the "language model as robot policy" paradigm.

## Key facts

- **Full name**: Robotic Transformer 2; published at CoRL 2023.
- **Core contribution**: Directly fine-tunes a PaLI-X / PaLM-E scale VLM, representing robot actions as text token outputs ([[Action Tokenization]]), with no separate policy head required.
- **[[Action Tokenization]]**: Discretizes continuous joint angles into 256-bin tokens, embeds them in the language vocabulary, and outputs the action sequence as part of autoregressive text generation.
- **Generalization ability**: Transfers understanding of objects, semantics, and common sense from web knowledge, achieving zero-shot/few-shot generalization to unseen instructions (e.g. identifying "place it in the container that is the same color as Coca-Cola").
- **Predecessor**: [[RT-1]] (35M Transformer policy, 130,000 real-robot demonstrations, but no web language pretraining); successor: [[Open X-Embodiment]] (RT-X, cross-robot data).
- **Control frequency**: About 1–3 Hz; compared with the 50 Hz of [[π₀ (pi-0)]], real-time performance is limited, but the emphasis is on semantic generalization.
- **Impact**: Directly inspired all subsequent VLA systems such as [[OpenVLA]], [[GR00T N1]], and [[π₀ (pi-0)]].

## Related

- [[Vision-Language-Action Model (VLA)]] — RT-2 is the foundational work of this paradigm
- [[Action Tokenization]] — the key design choice of RT-2
- [[Transformer]] — backbone architecture
- [[Open X-Embodiment]] — the joint dataset resulting from the data expansion after RT-2
- [[OpenVLA]] — the open-source community's reproduction and extension of RT-2
- [[π₀ (pi-0)]] — a subsequent VLA with higher frequency and stronger generalization
- [[GR00T N1]] — NVIDIA's humanoid VLA, influenced by the RT-2 paradigm
- [[SayCan]] — contemporaneous Google work on robot LLMs, but SayCan does not do end-to-end control
- [[Imitation Learning]] — RT-2 is essentially large-scale robot imitation learning
- [[Cross-Embodiment Generalization]] — the motivation for the RT-X / OXE expansion
- [[Google DeepMind]] — releasing institution
- [[Danfei Xu]] — researcher in a related field
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Real-Time Chunking (RTC)]]
- [[Token Pruning]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] (source card for the VLA lineage)
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
