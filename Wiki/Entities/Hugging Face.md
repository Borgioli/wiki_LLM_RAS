---
type: entity
category: org
aliases: [Hugging Face, HuggingFace, HF]
domains: [LLM & Deep Learning, Robotics]
tags: [entity, org, open-source, distributed-training, infrastructure]
updated: 2026-09-29
sources: 3
---
An open-source ML platform and research organization. In the material ingested into this vault so far, it appears not in the role of a "model hub" but as the party that **writes up frontier training engineering as publicly readable playbooks and provides open-source implementations to go with them**.

## Key Facts

- The **Ultra-Scale Playbook** (`huggingface.co/spaces/nanotron/ultrascale-playbook`) is the backbone material for the entire CS25 L04 lecture, taught by HF research engineer **Nouamane Tazi**. It breaks "1T parameters × 15T tokens × 1M context" down into two fundamental pain points: it does not fit in GPU memory (1T parameters, counting bf16 parameters + fp32 gradients + fp32 Adam states, is about **14 bytes/parameter ≈ 14 TB**, nearly 200 times more than the 80 GB of a single GPU), and serial execution on a single GPU is too slow.
- The playbook includes a **parallelism configuration cheat sheet**: it gives selection advice based on the constraints of GPU count, GPU memory, network speed, and global batch size. Its stance is clear: **more parallelism dimensions are not always better; every kind of parallelism trades communication for memory, so pick the smallest level that is sufficient** ("if it fits with ZeRO-1, don't go to ZeRO-3").
- **Nanotron** is HF's own distributed training library, and Nouamane is one of its core developers; together with **Torchtitan** (the official [[PyTorch]] reference implementation) and **Megatron-LM** ([[NVIDIA]]'s classic library), it is one of the open-source stacks that support full 5D parallelism. All three are built internally on the **process group abstraction**: `tp_group` / `dp_group` / `pp_group` are created at initialization, and each collective thereafter is issued only within the corresponding group.
- There is also the **Smol-Training Playbook** (`huggingface.co/spaces/HuggingFaceTB/smol-training-playbook`), aimed at small-model training.
- An actionable discipline conveyed by the lecture: **all forms of parallelism are mathematically equivalent to single-GPU training**, so as soon as the loss curve deviates, there is a bug in the implementation (a missing AllReduce somewhere, or inputs assumed to be synchronized that are actually not).

## Related

- [[3D Parallelism]] · [[ZeRO Optimization]] · [[Tensor Parallelism]] · [[Sequence Parallelism]]
- [[Mixture of Experts (MoE)]] - the only scenario where Expert Parallelism applies
- [[Gradient Accumulation]] · [[Activation Checkpointing]] · [[Mixed Precision Training]]
- [[NVIDIA]] · [[PyTorch]] · [[DeepSeek]] - DualPipe / DeepEP are the comparison implementations named in the playbook
- [[Tatsunori Hashimoto]] - CS336 L08 covers the same assembly from the systems side
- [[LeRobot]] - HF's counterpart on the robotics side: a robot learning library + a demonstration dataset format

## Appears in

- [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]]
- [[LeRobot Dataset Editor]] - appears via [[LeRobot]]: its v3.0 data layout and `get_feature_stats` / `aggregate_stats` are the technical prerequisites for that card
