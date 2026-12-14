---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/VLA/_SURVEY]]"
authors:
venue:
date:
tags: [survey, VLA, flow-matching, world-model, rl-post-training]
updated: 2026-08-03
---

## TL;DR

A self-compiled survey of 23 VLA papers within the vault, organized along five main threads (foundation VLA / reasoning and CoT / future frames and world models / efficiency and recipes / RL post-training). Core thesis: the field has evolved from "retrofitting a VLM into a discrete action token predictor" into a mature stack of **flow-matching action expert + parallel decoding of action chunks + cross-embodiment soft alignment + real-world RL**, and the bottleneck has shifted from architecture to data heterogeneity, inference latency and fragmented evaluation.

## Key Contributions / Claims

- **The recipe-level consensus comes from OpenVLA-OFT**: replacing autoregressive discrete tokens with **parallel decoding + action chunking + continuous actions + L1 regression** raises the average LIBERO success rate from 76.5% → **97.1%**, with bimanual ALOHA at 25 Hz; parallel decoding and continuous representation are the two largest sources of gain and have since become the default choices.
- **The three-stage evolution of the π family**: [[π₀ (pi-0)]] (PaliGemma + 300M flow-matching action expert, 50 Hz) → π-0.5 (heterogeneous co-training + hierarchical subtask reasoning, 10–15 minute long-horizon tasks in new home environments) → π-0.6 (RECAP: advantage-conditioned offline RL + autonomous trajectories/human interventions, doubling throughput and halving the failure rate on hard tasks).
- **Two counter-trend routes**: **EO-1** uses a single decoder-only Transformer to generate text and flow-matching actions in an interleaved fashion, with **no action-specific module**; **VLA-0** simply outputs action values as text, without modifying the vocabulary or adding an action head, and beats π-0.5-KI / OpenVLA-OFT / SmolVLA without large-scale action pretraining.
- **Four orthogonal solutions on the efficiency route**: CEED-VLA consistency distillation + early-exit (3.6×–4.1× speedup, <1% loss), FLOWER intermediate-layer fusion that prunes 30–50% of the later VLM layers (950M parameters, 200 H100 hours, SOTA at 4.53 on CALVIN ABC), OpenVLA-OFT parallel decoding, and Xiaomi-Robotics-0 asynchronous execution.
- **The conflict between reasoning and control is tackled head-on**: DeepThinkVLA uses hybrid attention (causal for CoT, bidirectional parallel for actions) + two-stage SFT→RL, where the architecture itself contributes +15.5% while RL alone gives only +2%; TIC-VLA instead performs latency-aware semantic state re-anchoring at the interface layer.
- **World models/memory entering VLA**: LingBot-VA (interleaved video-action autoregressive diffusion), FutureVLA (gated decoupling of the visual stream/motion stream, outperforming π-0 by 26.7% on real robots), VLA-JEPA (**leakage-free latent state prediction** in which the target encoder sees only future frames), MemoryVLA (perceptual-cognitive dual memory bank, +26 points on long-horizon tasks).
- **A low-cost paradigm for RL post-training**: Physical Intelligence's **RL Token** freezes the entire VLA and trains only a 1×2048 bottleneck token and a lightweight actor-critic, raising the success rate on four millimeter-level real-robot insertion tasks from 20% → **65%** within a few hours, at up to 3× the speed.
- **Explicitly named shortcomings**: benchmark fragmentation (LIBERO/SimplerEnv/CALVIN/RoboCasa cannot be directly compared across papers, and real-robot rollout sample sizes are small), the barrier to reproduction (hundreds of GPU-months), a lack of theory for action representation (action manifolds, leakage-free latents and soft prompts are all empirically driven), and **safety and interpretability being almost entirely absent** (only success rates are reported, with no collision rates/force limits/uncertainty).

## Related

- Entities: [[OpenVLA]] · [[π₀ (pi-0)]] · [[GR00T N1]] · [[Physical Intelligence]] · [[NVIDIA]] · [[LIBERO]] · [[Open X-Embodiment]] · [[V-JEPA 2]] · [[RT-2]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[Flow Matching]] · [[Action Chunking]] · [[Diffusion Transformer (DiT)]] · [[Cross-Embodiment Generalization]] · [[World Model]] · [[JEPA (Joint Embedding Predictive Architecture)]] · [[Chain-of-Thought]] · [[Reinforcement Learning]] · [[LoRA]]
- [[CALVIN]]
- [[RL Post-Training (for VLA)]]
- [[SimplerEnv]]
- [[Vision-Language Model (VLM)]]

## Related sources

- Taxonomy perspective: [[VLA Model Survey - An Action Tokenization Perspective]] (classifies by action token, complementing this note's classification by main thread)
- Big picture: [[Survey 10 - Cross-Paper Synthesis]] · [[Survey 04 - Manipulation]]
- Single-paper cards: [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] · [[OpenVLA - An Open-Source Vision-Language-Action Model]] · [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] · [[RT-2 - Vision-Language-Action Models Transfer Web Knowledge to Robotic Control]]
- Data side: [[Survey of Human Data Transfer in Dexterous Manipulation]]

> For details, see the original: `source_path`.
