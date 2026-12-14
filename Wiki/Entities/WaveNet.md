---
type: entity
category: system
aliases:
  - WaveNet
  - Hierarchical Fusion
domains:
  - LLM & Deep Learning
tags:
  - generative-model
  - audio
  - deepmind
updated: 2026-06-04
sources: 1
---

A hierarchical autoregressive audio generation model released by [[Google DeepMind]] in 2016. It models raw waveforms directly with dilated causal convolutions, and is the source of the hierarchical CNN architecture referenced in [[makemore]] Lecture 06.

## Key facts

- Core innovation: dilated causal convolution + gated activation, with a receptive field that grows exponentially with the number of layers, capturing long-range dependencies.
- Autoregressive generation: prediction is sample by sample, with a softmax over 256 mu-law quantized values at each step.
- Performance: its MOS (Mean Opinion Score) approached the quality of human recordings for the first time, marking a milestone for neural TTS.
- Slow inference: step-by-step sampling leads to poor real-time performance; the later Parallel WaveNet (knowledge distillation) solved this problem.
- In [[makemore]], it is simplified into a hierarchical CNN reference for a character-level language model, with the audio-specific components removed and the idea of a hierarchical receptive field retained.

## Related

- [[Google DeepMind]] — releasing organization
- [[makemore]] — teaching project that references this architecture
- [[Andrej Karpathy]] — explains this architecture in makemore
- [[Transformer]] — the mainstream architecture that later replaced WaveNet
- [[Large Language Model]] — shared foundation in the autoregressive modeling approach

## Appears in

- [[Lecture 06 - makemore WaveNet Hierarchy]]
