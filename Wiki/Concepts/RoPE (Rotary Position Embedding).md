---
type: concept
aliases: [Rotary Position Embedding, RoPE, RoFormer]
domains: [LLM & Deep Learning]
tags: [concept, transformer, position-encoding, attention, architecture]
updated: 2026-11-20
sources: 6
---
**RoPE (Rotary Position Embedding, Jianlin Su, RoFormer 2021)** **rotates** the query/key vectors according to position. Using the single geometric fact that "inner products are invariant under rotation", it makes the attention score $\langle R_i q, R_j k\rangle = q^\top R_{j-i} k$ depend only on the relative position $j-i$. CS336 L03 lists it as one of the five converged consensus choices of modern dense LMs (pre-norm + [[RMSNorm]] + SwiGLU + RoPE + [[Grouped-Query Attention (GQA)]]).

## Why It Matters

Attention itself is permutation-invariant -- without injected position information, the model simply cannot see word order. Yet none of the three earlier schemes achieves "purely relative": expanding the sinusoidal form $\langle v_x+PE_i,\,v_y+PE_j\rangle$ leaves two cross terms that introduce absolute position; absolute is not relative by its very name; and T5-style relative bias, although it depends on $i-j$, is a bias added to the attention matrix, "technically relative, but not really an embedding" (in Tatsu's words).

**What happens without RoPE**: the model's position signal either leaks absolute position, or gets stuffed into the embedding layer -- and the embedding has to pass through dozens of layers of transformations, so by the time attention is computed, the position information has long been blurred by mixing. The key engineering point of RoPE is precisely that it is **applied to Q/K inside attention rather than at the embedding layer**, which amounts to re-injecting a clean position signal at every layer. This is also the premise that allows long-context schemes to keep modifying it.

In implementation, a d-dimensional vector is split into d/2 pairs of two-dimensional planes, and each pair is rotated independently by $\theta_i^{(k)} = i\cdot\omega_k$: low-frequency pairs (small $\omega$) encode long-range differences, and high-frequency pairs encode neighbor relations -- essentially a Fourier basis. The cost also lies here: sin/cos are periodic functions, so under long context the rotation angles of the high-frequency dimensions "wrap around", which is the direct mechanism behind the failure of long-range extrapolation.


## Prerequisites

- [[Transformer]] → [[Softmax]] → (this concept)

You must first accept the fact that **attention itself is permutation-invariant** -- without injected position information, the model simply cannot see word order. All the ingenuity on this page lies in **where the injection happens**: it is applied to Q/K inside attention rather than at the embedding layer, which amounts to re-injecting a clean position signal at every layer, instead of letting it pass through dozens of layers and be blurred away by mixing.

## Variants / Lineage

| Variant | Change | Source |
|---|---|---|
| RoPE | Q/K undergo block-wise 2D rotation according to position | RoFormer 2021 → GPT-J / PaLM → almost all dense LMs from 2024 on |
| NoPE | Simply adds no position encoding and relies on content for long-range retrieval | The full-attention layers of Cohere Command A (avoiding the wrap-around of RoPE's high-frequency dimensions) |
| P-RoPE | Rotates only the first two dimensions of head_dim | Gemma 4, to save compute on small models |
| MRoPE | Splits the position space into three axes (time/width/height), applies RoPE to each, then concatenates | Qwen2-VL ([[Qwen-VL]]), extending 1D position to the 3D of video |
| Interleaved MRoPE | t/w/h are assigned to the frequency space in an interleaved fashion | Qwen3-VL -- fixes Qwen2's "time axis has only low frequencies, height axis has only high frequencies" |

## vs.

- **vs. sinusoidal / learned absolute**: those two inject into the embedding **additively**, while RoPE injects into attention **multiplicatively** (by rotation); the former leave absolute position terms, while the latter structurally eliminates them.
- **vs. relative attention bias (T5/Chinchilla)**: it likewise depends only on $i-j$, but it is an additive bias on the attention matrix and cannot be written in the form of an embedding inner product, so it cannot be naturally reused with kernels such as [[Flash Attention]] that operate on Q/K as their unit.
- **vs. [[Sliding Window Attention (SWA)]]**: SWA limits "how far one can see", while RoPE determines "how the position of what is seen is encoded". In long-context hybrids the two are complementary -- Command A has its SWA layers use RoPE and its full layers use NoPE.

## Related

- [[Transformer]] · [[Softmax]]
- [[Sliding Window Attention (SWA)]] -- its partner in long-context hybrids
- [[Multi-head Latent Attention (MLA)]] -- MLA's low-rank compression conflicts with RoPE, so a few extra dimensions must be reserved for it
- [[Vision Transformer (ViT)]] · [[Qwen-VL]] -- in multimodal settings, position goes from 1D to 2D/3D

## Appears in

- [[CS336 L03 - Modern Transformer Architecture Consensus]]
- [[CS336 L17 - Multimodal Models]]
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] -- maps the (t,y,x) of action elements into the native 3D RoPE of the video backbone; replacing it with absolute position encoding makes the hand / robot conditions collapse to 0.05–0.08
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] (3D RoPE carries "pseudo-actions": the coordinates of a target token = context coordinates + displacement, which may fall outside the grid and may be non-integer)
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Sliding Window Attention (SWA)]] -- the long-context companion: SWA limits "how far one can see", while RoPE determines "how the position of what is seen is encoded".
- [[Multi-head Latent Attention (MLA)]] -- this is where RoPE's structural wound breaks open: position rotation disrupts latent pre-merging, and DeepSeek can only keep a small number of dimensions dedicated to rotation.
- [[Flash Attention]] -- why T5-style relative bias lost to RoPE: an additive bias cannot be written as a Q/K inner product and cannot be naturally reused with this class of kernels.
