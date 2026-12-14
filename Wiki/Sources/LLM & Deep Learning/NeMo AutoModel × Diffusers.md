---
type: source
domains: [LLM & Deep Learning]
source_path: "(No raw note -- release post; key points are captured in this card)"
url: https://huggingface.co/blog/nvidia/scale-diffusers-finetuning-nemo-automodel
authors: Pranav Prashant Thombre, Linnan Wang, Alexandros Koumparoulis et al. (NVIDIA) + Sayak Paul (Hugging Face)
venue: Hugging Face Blog (joint NVIDIA × Hugging Face release)
date: 2026-07
tags: [diffusion, fine-tuning, distributed-training, flow-matching, LoRA, nemo, nvidia]
updated: 2026-07-27
aliases: [NeMo AutoModel, NeMo Automodel Diffusers]
---

## TL;DR

An NVIDIA × Hugging Face integration: it brings **production-grade distributed diffusion model training** to any Diffusers-format model on the Hub, with **no checkpoint conversion and no need to rewrite code for new models**. Open-sourced under Apache 2.0 and already included in the Diffusers training documentation.

## Key Contributions / Claims

- **NeMo AutoModel** is a PyTorch **DTensor-native** training library (part of the NeMo framework), with two design principles:
  - **Hugging Face native** — point `pretrained_model_name_or_path` directly at a Diffusers model ID on the Hub to start training; loading uses Diffusers model classes (e.g. `WanTransformer3DModel`), generation uses Diffusers pipelines (e.g. `WanPipeline`), and checkpoints flow cleanly back into the Diffusers ecosystem.
  - **One program, any scale** — **the parallelism strategy is a config option rather than a code rewrite**: switching among FSDP2 / tensor parallel / expert parallel / context parallel / pipeline parallel is done by declaring it in the config.
- ⚠️ **Currently only flow-matching models are supported**. Under the hood it uses [[Flow Matching]] as the training objective, combined with **latent-space training** (pre-encoded VAE outputs) and **multi-resolution bucketed dataloading** to improve throughput.
- Out-of-the-box fine-tuning recipes cover: Wan 2.1 T2V 1.3B/14B (1.3B runs on a single 40GB A100) · Wan 2.2 T2V A14B (27B MoE, 14B activated per step) · FLUX.1-dev (12B) · FLUX.2-dev (32B) · HunyuanVideo 1.5 (13B) · Qwen-Image (20B MMDiT); all except Wan 2.2 have LoRA recipes.
- Workflow: pre-encode the dataset → launch training with a ready-made YAML → generate from the fine-tuned checkpoint.

## Involved

- Entities: [[NVIDIA]] · [[Hugging Face]] · [[FLUX]] · [[Qwen-Image]]
- Concepts: [[Flow Matching]] · [[Diffusion Model]] · [[LoRA]] · [[3D Parallelism]] · [[Fully Sharded Data Parallel (FSDP)]] · [[Tensor Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Related sources

- [[Nemotron 3 Embed]] — an NVIDIA release from the same period, whose fine-tuning/distillation recipes are also based on NeMo AutoModel
- [[Modern GPU Programming for MLSys]] — the foundational side of distributed training and GPU programming
