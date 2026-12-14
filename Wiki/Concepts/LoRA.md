---
type: concept
aliases: ["Low-Rank Adaptation"]
domains: [LLM & Deep Learning]
tags: ["peft", "fine-tuning", "efficiency", "llm"]
updated: 2026-11-02
sources: 15
---

# LoRA

**Low-Rank Adaptation**: a parameter-efficient fine-tuning (PEFT) method. Core idea: freeze the original weight matrix W of the pretrained model and inject only a pair of low-rank matrices A (d×r) and B (r×k) in a side branch, where r ≪ min(d,k). In the forward pass the output becomes Wx + BAx, and backpropagation updates only A and B.

Proposed by Hu et al. (2021), who found that in [[Large Language Model]] adaptation tasks, setting r to 4~16 is enough to reach performance close to that of full fine-tuning, while the number of trainable parameters drops by a factor of several tens or more.

## Why It Matters

- Greatly reduces the GPU memory and storage cost of fine-tuning: different tasks only need to save their own low-rank increments, and the base model is shared
- At inference time, BA can be merged back into W (zero extra latency)
- Has become the de facto standard for adapting LLMs/diffusion models in the open-source community (widely used in Stable Diffusion LoRA and in domain-specific fine-tuning of [[Large Language Model]]s)


## Prerequisites

- [[Supervised Fine-Tuning]] → [[Mixed Precision Training]] → (this concept)

[[Supervised Fine-Tuning]] provides what it aims to save (the GPU memory and storage of full-parameter fine-tuning), and [[Mixed Precision Training]] provides the layer where the means of saving lies (the relationship between numerical precision and GPU memory; QLoRA compressing the base model to 4-bit follows directly along this line). **The key property is that $BA$ can be merged back into $W$ at inference, with zero extra latency** — this is what substantively distinguishes it from the adapter family.

## Variants/Lineage

| Variant | Key Points |
|------|------|
| QLoRA | 4-bit quantized base model + LoRA, further compressing GPU memory |
| DoRA | Decomposes weights into magnitude + direction and adapts each separately |
| AdaLoRA | Adaptively allocates the rank r across different layers |
| LoKr / LoHa | Replaces matrix factorization with Kronecker/Hadamard products |

## vs. Adjacent Concepts

- **vs. Full Fine-tuning**: tens of times fewer parameter updates, but slightly lower performance when data is plentiful
- **vs. Adapter**: Adapter inserts new modules in series between layers (adds inference latency); LoRA can be merged back into the weights with no extra latency
- **vs. Prefix Tuning / Prompt Tuning**: LoRA modifies the weights themselves, whereas the other two modify the input representation

## Related

- [[Large Language Model]]
- [[Supervised Fine-Tuning]]
- [[Post-Training]]
- [[Mixed Precision Training]]
- [[Scaling Laws]]
- [[Layer Skipping]]
- [[RL Post-Training (for VLA)]]

## Appears in

- [[Cosmos-H-Surgical]]
- [[DreamGen - Video World Models for Robot Learning]] (fine-tunes a video WM without forgetting the internet video prior)
- [[Towards Suturing World Models]]
- [[OpenVLA - An Open-Source Vision-Language-Action Model]] (training only 1.4% of the parameters at rank=32 nearly matches full fine-tuning; VLAs can be fine-tuned on a single GPU)
- [[VPP2]] — ⭐ the purpose is not to save GPU memory but to **protect pretrained capabilities**: the video DiT is frozen in the early phase of action training, after which only LoRA is used to adapt the backbone
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] — rank-32 LoRA added to the q/v projections of the last 4 blocks of a frozen DINOv3 for deformation-aware contrastive pretraining, then transferred as a whole into the policy
- [[Rollback - Experience Backtracking in World Models|Rollback]] — test-time physics grounding for world models: LoRA updates with 400 SFT steps + 100 DMD steps per round
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] — training only the action-related LoRA (rank 128, 404M parameters) is enough to plug four types of actions into Wan2.2-A14B
- [[QE Neural Networks - Week 8]] — ECE/CS 559 Fall 2026, Week 8: training and adapting foundation models (SFT / LoRA / DPO / RAG)

## Next

- [[Quantization]] — the other half of QLoRA; only the two stacked together make up the practical recipe for fine-tuning large models on consumer-grade GPUs.
- [[RL Post-Training (for VLA)]] — a non-obvious use: "large pretrained VLA + LoRA + on-policy RL" naturally mitigates catastrophic forgetting in lifelong settings.
- [[Post-Training]] — back to the big picture: it is the lowest-cost tier in this pipeline.
