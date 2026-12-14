---
type: entity
category: system
aliases:
  - RunPod
domains:
  - Projects
tags: []
updated: 2026-06-04
sources: 1
---

A cloud platform for on-demand GPU rental that offers high-end cards such as the RTX 4090 (about $0.50/hr). It is the main source of compute over the project's 12-week cycle, with total spend of about $200.

## Key facts

- Business model: billed per second, with two modes, **Pod** (persistent environment) and **Serverless** (stateless inference); the project uses Pod mode for [[YOLOv8]] training and reinforcement learning experiments.
- Primary GPU: **RTX 4090** (24 GB VRAM, ~$0.50/hr), which meets the needs of [[YOLOv8]] fine-tuning and small-to-medium-scale RL training.
- Competitors: Vast.ai, Lambda Labs, [[NVIDIA]] DGX Cloud, etc.; RunPod stands out for price and ease of use.
- The project's total compute budget is **about $200**, roughly 400 GPU hours, which drives Phase 1 vision training and Phase 2 [[Game AI]] policy training.
- Supports custom Docker images, making it easy to package [[ROS2]] and [[Isaac Sim]] dependencies into the training environment (simulation runs locally, inference/training in the cloud).

## Related

- [[YOLOv8]]
- [[Isaac Sim]]
- [[OpenSpiel]]
- [[Game AI]]
- [[NVIDIA]]

## Appears in

- [[Boardgame Robot Arm Plan]]
