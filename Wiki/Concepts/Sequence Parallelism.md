---
type: concept
aliases: [Sequence Parallelism, SP]
domains: [LLM & Deep Learning]
tags: [concept, parallelism, distributed-training, activation-memory, systems]
updated: 2026-08-03
sources: 2
---
**Sequence Parallelism (SP)** splits **pointwise operators** such as LayerNorm / Dropout / residual into 1/T slices along the **sequence axis**, all-gathers them back into the full sequence before entering a matmul, and reduce-scatters to split them again on the way out. It is not an independent dimension of parallelism but an add-on to [[Tensor Parallelism]] -- DP × TP × PP is 3D, and adding SP makes it 4D.

## Why it matters

The reason it exists comes down to one concrete subtraction. Per-layer activation memory (Korthikanti+ 2022):

```
activation ≈ 34·s·b·h  +  5·a·s²·b/h
```

TP splits along the hidden dimension and can split away 24·sbh (MLP/attention matrices) and 5·a·s²·b/h (the attention quadratic term), but **the remaining 10·sbh cannot be split**: the in/out of LayerNorm (4 sbh), the Dropout mask (2 sbh), and the attention input residual (4 sbh). These are pointwise -- each position is processed independently, with no reduction along the hidden dimension, so splitting along hidden does nothing for them.

**What happens without it**: you think TP=8 divides activation memory by 8, but in fact 10·s·b·h always sits underneath, and it grows with sequence and batch. After adding SP:

```
TP+SP ≈ 34·s·b·h / T  +  5·a·s²·b/(h·T)
```

**Perfect linear scaling**; stack the recomputation of [[Flash Attention]] on top to drop the quadratic term as well, and you get `34·s·b·h / T`, the lower bound on activation memory for normal training -- any engineering exercise in "fitting a model onto GPUs" starts its calculation from this. The reason this is so critical is that the [[ZeRO Optimization]] line of work **does not split activation memory at all**, and it is one of the two hard limits that push people from pure data parallelism toward model parallelism.

## Mechanism and cost

- The collective pattern is the exact dual of TP: **all-gather in the forward, reduce-scatter in the backward** (yet another payoff of the identity `AllReduce = ReduceScatter + AllGather`), so the total number of bytes communicated is the same as for pure TP, and SP is a tier of memory savings that is almost "free".
- A free byproduct: because the backward of all-gather is reduce-scatter, **LayerNorm gradients are synchronized automatically**, with no need to add an all-reduce by hand.
- An intuition bridge: in spirit, SP is **FSDP for activations** (store activations sharded, all-gather to assemble them when needed, split them back after use). This "materialize on demand" pattern recurs throughout systems design; it is also why SP, like TP, is constrained by the NVLink domain (TP is almost always ≤ 8), and in engineering practice the two are often placed in the same communication group.

## vs.

- **vs. [[Tensor Parallelism]]**: they split different axes (seq vs hidden) and govern different objects (pointwise op vs matmul). The two are companions rather than substitutes -- Gemma 2 follows the TPU philosophy and uses no PP at all, relying precisely on TP+SP.
- **vs. Context Parallelism (CP, Ring Attention)**: it also splits along the sequence, but CP acts on **attention itself** rather than pointwise ops, and exists specifically for long-context training (used in the long-context extension stage of Llama 3 405B). The conditions of applicability are completely different: SP is standard equipment with TP, while CP is "only if you need it".
- **vs. [[Activation Checkpointing]]**: both save activation memory, but SP pays with **communication** while checkpointing pays with **computation**, and the two can be stacked.
- **vs. [[ZeRO Optimization]]**: ZeRO splits static memory such as parameters/gradients/optimizer state, while SP splits dynamic activations -- peak training GPU memory falls precisely on the activations at the end of the forward + the start of the backward.

## Related

- [[Tensor Parallelism]] · [[3D Parallelism]] · [[Mixture of Experts (MoE)]] -- SP and EP are two extra axes on the same composition diagram
- [[ZeRO Optimization]] -- the part it cannot split is precisely SP's territory
- [[Collective Operations]] -- the duality of all-gather / reduce-scatter
- [[Activation Checkpointing]] · [[Flash Attention]] -- two other ways to cut activation memory
- [[Data Parallelism]]
- [[Pipeline Parallelism]]

## Appears in

- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
