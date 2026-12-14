---
type: source
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_OpenVLA - An Open-Source Vision-Language-Action Model]]"
authors: Moo Jin Kim, Karl Pertsch, Siddharth Karamcheti, Ted Xiao, Ashwin Balakrishna, Suraj Nair, Russ Tedrake, Dorsa Sadigh, Sergey Levine, Percy Liang, Chelsea Finn, et al.
venue: CoRL 2024 (arXiv 2406.09246)
date: 2024-06-13
tags: [vla, vla-foundations, plwm-background, open-source-model, prismatic-vlm, open-x-embodiment, lora, quantization]
updated: 2026-07-23
aliases: [OpenVLA Paper]
---
## TL;DR

**The first fully open-source generalist robot VLA**: 7B parameters, built on the Prismatic-7B VLM backbone (DinoV2 + SigLIP dual vision encoders + 2-layer MLP projector + Llama 2 7B), trained with next-token prediction on 970k real-robot trajectories from Open X-Embodiment (reusing RT-2's action discretization). Three core conclusions: ① at 7B it surpasses the closed-source RT-2-X (55B) by 16.5% in absolute success rate; ② LoRA training only 1.4% of the parameters matches full fine-tuning, taking 10–15h on a single A100; ③ 4-bit quantization halves GPU memory without lowering success rate, allowing deployment at ~6Hz on an RTX 4090. It turns the paradigm that RT-2 proved feasible, but kept closed-source and huge, into a practical starting point that any lab can download, fine-tune, quantize and deploy.

## Key Contributions / Claims

- Open-sourcing is itself a technical contribution: its own weights / training code / fine-tuning notebooks / data mixtures are all open (the upstream SigLIP / DinoV2 / Llama 2 weights are open, but their training data and code are not public), making it a reproducible, hackable public base for later work such as π₀ / GR00T / surgical VLAs.
- **LoRA + quantization** = a realistic entry ticket for surgical labs with little data and little compute to adapt a VLA (no large cluster needed).
- **Dual vision encoders** (DinoV2 spatial + SigLIP semantic) improve fine-grained spatial reasoning, which is structurally the same need as mm-level needle-tip localization in surgery.
- A systematic study of downstream VLA adaptation: the vision encoder must be fine-tuned, 224px is sufficient, and OpenX pretraining is crucial to adaptation ability; the main weakness is semantic generalization.

## Involves

- Entities: [[OpenVLA]] · [[Open X-Embodiment]] · [[Stanford University]] · [[UC Berkeley]] · [[Toyota Research Institute]] · [[Sergey Levine]] · [[Chelsea Finn]] · [[Russ Tedrake]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Action Tokenization]] · [[LoRA]] · [[Imitation Learning]] · [[Cross-Embodiment Generalization]]

## Related sources

- VLA lineage: predecessor [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]] → **OpenVLA** → [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] → [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]]; starting point [[RT-1 - Robotics Transformer for Real-World Control at Scale]]
- Fine-tuning baseline: [[Diffusion Policy - Visuomotor Policy via Action Diffusion]] (stronger on narrow tasks)
- Surgical deployment: [[Cosmos-H-Surgical]] (swaps in the GR00T backbone) · roadmap [[Background Roadmap - PLWM Getting-Started Roadmap]] · [[Notes - Predictive Latent World Models]]

> See the original text for details. Frozen (codex review + PDF verification, 2026-07-23).
