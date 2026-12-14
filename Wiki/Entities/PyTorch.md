---
type: entity
category: system
aliases: ["pytorch", "torch"]
domains: [LLM & Deep Learning]
tags: ["framework", "deep-learning", "autograd", "python"]
updated: 2026-06-04
sources: 7
---

# PyTorch

An open-source deep learning framework whose development was led by Facebook AI Research (now Meta AI). Known for its dynamic computation graph (eager execution) and Pythonic API, it has become the most mainstream deep learning tool in academia and industry.

## Key facts

- **Core design**: Based on dynamic graphs (define-by-run), it is intuitive to debug and friendly to rapid research iteration; TorchScript / `torch.compile` can compile to static graphs for production performance
- **[[Autograd]] engine**: Automatic differentiation is the cornerstone of PyTorch; [[Andrej Karpathy]] reproduced its principles in [[micrograd]] with minimal code
- **Ecosystem**: torchvision, torchaudio, HuggingFace Transformers, Lightning, and others all use PyTorch as their backend
- **Distributed**: Native support for DDP, FSDP (corresponding to the [[ZeRO Optimization]] approach), and [[Mixed Precision Training]]
- **Compilation optimization**: `torch.compile` (based on Triton / Inductor) can deliver substantial speedups without code changes
- [[Andrej Karpathy]]'s [[nanoGPT]], [[makemore]], and [[minBPE]] are all implemented in PyTorch and serve as standard teaching tools

## Related

- [[Autograd]]
- [[Backpropagation]]
- [[Mixed Precision Training]]
- [[ZeRO Optimization]]
- [[nanoGPT]]
- [[micrograd]]
- [[Andrej Karpathy]]
- [[Large Language Model]]
- [[Collective Operations]]
- [[Hugging Face]]
- [[Kernel Fusion]]
- [[Triton]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[Lecture 01 - micrograd Intro to Backpropagation]]
- [[ML Coding Interview Prep]]
- [[OpenAI Research Interview Organized Prep]]
