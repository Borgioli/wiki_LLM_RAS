---
type: entity
category: system
aliases:
  - OpenVLA
domains:
  - Robotics
  - Surgery Robotics
tags: []
updated: 2026-07-22
sources: 16
---

An open-source 7B-parameter [[Vision-Language-Action Model (VLA)]], built on the Prismatic VLM backbone and fine-tuned on the [[Open X-Embodiment]] dataset. It is the community-standard benchmark model for evaluating VLAs in both academia and industry.

## Key facts

- **Scale**: 7B parameters (Prismatic-7B, based on LLaMA-2 + SigLIP vision encoder).
- **Training data**: 970k demonstration trajectories from [[Open X-Embodiment]] (OXE), covering a variety of robot embodiments and tasks.
- **Design**: Inherits the [[Action Tokenization]] strategy of [[RT-2]], discretizing continuous actions into tokens and decoding them autoregressively.
- **Openness**: Weights, training code and evaluation scripts are all open-source (huggingface + GitHub), enabling the community to run controlled ablations on the same backbone.
- **Limitations**: Inference speed is about 6 Hz (GPU), below the requirements of real-time control; the [[Action Tokenization]] approach loses action precision, so effectiveness on fine manipulation tasks is limited.
- **OpenVLA-OFT** (subsequent improvement): Switches to a continuous action head (parallel decoding + regression) to improve speed and precision.
- **Status**: Most new VLA papers currently use OpenVLA as the baseline for comparison, making it the equivalent of the "ImageNet model" of the VLA field.
- **Comparison**: [[π₀ (pi-0)]] uses a [[Flow Matching]] continuous action head and clearly outperforms OpenVLA on fine manipulation; [[GR00T N1]] focuses on the humanoid embodiment.

## Related

- [[Vision-Language-Action Model (VLA)]] — the paradigm to which OpenVLA belongs
- [[RT-2]] — source of the idea; OpenVLA is its open-source implementation and extension
- [[Open X-Embodiment]] — training dataset
- [[Action Tokenization]] — core action representation
- [[Transformer]] — backbone
- [[Imitation Learning]] — training paradigm
- [[π₀ (pi-0)]] — a stronger successor VLA that uses flow-matching continuous actions
- [[GR00T N1]] — a VLA following a different route
- [[Cross-Embodiment Generalization]] — one of the core goals of OpenVLA
- [[Danfei Xu]] — related researcher
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Layer Skipping]]
- [[RL Post-Training (for VLA)]]
- [[Real-Time Chunking (RTC)]]
- [[SimplerEnv]]
- [[Token Pruning]]
- [[VIMA]]

## Appears in

- [[OpenVLA - An Open-Source Vision-Language-Action Model]] (VLA lineage source card)
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
