---
type: concept
aliases:
  - Transformer
  - Attention Mechanism
  - Self-Attention
  - Transformer Policy
  - Multi-Head Attention
  - Sequence Modeling
  - Positional Encoding
domains:
  - Surgery Robotics
  - LLM & Deep Learning
  - Interview Prep
tags:
  - architecture
  - attention
  - sequence-modeling
  - interview
updated: 2026-09-01
sources: 35
---

**Transformer** is a sequence modeling architecture proposed by Vaswani et al. (Google, 2017, "Attention Is All You Need"). Built around **Scaled Dot-Product Attention** and **Multi-Head Attention**, it completely replaces RNN/LSTM: the path length between any two tokens drops to a constant 1 (vs. O(T) for RNNs), which makes modeling long-range dependencies fundamentally feasible.

Core computation: `Attention(Q,K,V) = softmax(QK^T / √d_k) V`. The multi-head version projects Q/K/V into h subspaces, performs attention in parallel and concatenates the results; followed by Add&Norm + FFN, this forms one block.

## Why It Matters

- **Unified LLM backbone**: GPT (causal decoder), BERT (bidirectional encoder) and T5 (encoder-decoder) are all based on the Transformer; [[Large Language Model]] is almost synonymous with "big Transformer".
- **Robotics/surgical backbone**: [[ACT (Action Chunking with Transformers)]], [[SurgFUTR]], [[Vision-Language-Action Model (VLA)]] and others all use Transformers for temporal action prediction or video understanding.
- **Guaranteed interview question**: the [[Interview Prep]] domain requires being able to hand-write a single-layer self-attention (including the QKV matrices, mask, softmax and output projection) and to debug 4 classes of common bugs (dimension errors, causal mask direction, numerical overflow, missing position encoding).
- **[[Flash Attention]]**: an IO-aware attention implementation that reduces computation and GPU memory for long sequences from O(N²) to near-linear; an important engineering-side derivative.


## Prerequisites

- [[Backpropagation]] → [[Tokenization]] → [[Layer Normalization]] → (this concept)

[[Tokenization]] is the link most easily skipped and the one most worth keeping: attention operates on token sequences, and token boundaries are determined by BPE -- the root of phenomena such as "the model cannot count the r's in strawberry" lies here, not in the architecture. [[Layer Normalization]] determines the Pre-LN / Post-LN choice, a design decision that still affects training stability today.

## Variants / Lineage

- **GPT family (causal Decoder-only)**: [[nanoGPT]] / [[GPT-2]] are used for teaching LLM training, using only a causal mask.
- **ViT (Vision Transformer)**: cuts an image into patches treated as tokens; the mainstream backbone in computer vision.
- **DiT (Diffusion Transformer)**: replaces U-Net with a Transformer for denoising; the mainstream choice for [[Latent Video Diffusion]].
- **Cross-Attention**: the Query comes from one sequence (e.g. language) and the Key/Value from another (e.g. images); it is the core module with which VLA and ACT fuse multiple modalities.
- **[[Flash Attention]]** / MLA (Multi-head Latent Attention, DeepSeek): engineering optimization variants.

## vs.

- vs. **RNN/LSTM**: RNNs process sequentially, suffer from vanishing gradients and are weak at long-range dependencies (path O(T)); the Transformer is fully parallel with path O(1), but its complexity is quadratic in sequence length.
- **[[Layer Normalization]] vs. [[Batch Normalization]]**: the Transformer uses LayerNorm (which normalizes over the sequence of a single sample); BatchNorm is unstable in sequence settings.
- vs. **Mamba / SSM**: state space models (Selective State Space) attempt to replace Attention with near-linear complexity; they currently have an advantage on ultra-long sequences (>100K tokens), but their general capability is still weaker than that of the Transformer.

## Related

- [[Large Language Model]] — the Transformer is the unified architecture of LLMs
- [[nanoGPT]] / [[GPT-2]] — Transformer teaching implementations
- [[Flash Attention]] — IO-aware efficient Attention implementation
- [[ACT (Action Chunking with Transformers)]] — Transformer application in robot action prediction
- [[SurgFUTR]] — Transformer pretraining in surgical prediction
- [[Diffusion Policy]] — diffusion policy on a Transformer backbone
- [[Layer Normalization]] — standard normalization in Transformers
- [[Latent Video Diffusion]] — the DiT route uses a Transformer for denoising
- [[Backpropagation]] — the foundation of Transformer training
- [[Causal Language Model]] — the GPT-family Transformer variant
- [[Albert Gu]]
- [[CLIP]]
- [[Gated Linear Unit (GLU)]]
- [[H-Net (Hierarchical Network)]]
- [[In-Context Learning]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[LLaVA]]
- [[Mamba]]
- [[Mixture of Experts (MoE)]]
- [[Mixture-of-Transformers (MoT)]]
- [[Multi-head Latent Attention (MLA)]]
- [[Object-Centric Representation]]
- [[RMSNorm]]
- [[RoPE (Rotary Position Embedding)]]
- [[Sliding Window Attention (SWA)]]
- [[State Space Model (SSM)]]
- [[Tatsunori Hashimoto]]
- [[Tensor Parallelism]]
- [[Tokenization]]
- [[Vision Transformer (ViT)]]
- [[Layer Skipping]]
- [[Self-Supervised Learning]]
- [[VIMA]]
- [[Vision-Language Model (VLM)]]
- [[Embedding]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[ACT-ALOHA - Action Chunking with Transformers]]
- [[Anthropic Research Interview Organized Prep]]
- [[DDPM - Denoising Diffusion Probabilistic Models]]
- [[DiT - Scalable Diffusion Models with Transformers]]
- [[Lecture 07 - Building GPT from Scratch]]
- [[Lecture 10 - Reproducing GPT-2 124M]]
- [[ML Coding Interview Prep]]
- [[OpenAI Research Interview Organized Prep]]
- [[OpenAI Research Interview Public Questions]]
- [[Transformer - Attention Is All You Need]]
- [[Transformer Math 101 (Source Card)]]
- [[Expanded CRCD]] -- Time Series Transformer used to predict foot pedal states from sliding windows of kinematics; the best window length for cross-surgeon zero-shot is inconsistent with that for the in-distribution test set
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Large Language Model]] -- add scale on top of the architecture, and see how next-token prediction went from a training trick to a general learning objective.
- [[Flash Attention]] -- the same attention, switching from the math to the systems view: why its bottleneck is HBM rather than FLOPs.
- [[RoPE (Rotary Position Embedding)]] -- the sinusoidal position encoding of the original paper has long since been replaced; this is the entry point to understanding long-context extrapolation.
