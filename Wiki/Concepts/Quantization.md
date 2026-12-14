---
type: concept
aliases: [Quantization, Low-precision inference, Model quantization]
domains: [LLM & Deep Learning]
tags: [inference, precision, systems, compression, llm]
updated: 2026-08-03
sources: 7
---
**Quantization** lowers the weights, activations, or KV cache from bf16 to a smaller bit width (int8 / int4, fp8 / fp4), representing the same model with fewer bits. It is lossy: the output distribution really does change.

## Why it matters

It hits both bottlenecks at once: the decode phase is memory-bound, so moving fewer bytes means higher effective bandwidth; the prefill phase is compute-bound, and low-precision [[Tensor Cores]] give a near-linear throughput gain. So FP8 → FP4 is about 2× in both cases.

**Counterfactual**: without quantization, the model has to reside in [[HBM]] as bf16, and the parameter byte count directly caps the model size and batch size that a single card can hold; moreover, the [[KV Cache]] has to compete with the parameters for the same HBM (the KV cache of Llama-2 13B / S=1024 / bs=64 is about 53.7 GB, twice as large as the 26 GB of parameters). On-device deployment would be essentially out of the question, and the industry-standard combination of `GQA + int8`, which "shrinks the KV cache and parameters → fits a larger batch → doubles throughput", would not work either.

The cost must be verified at the **application level**: quantization is not a transparent speedup. Precision loss accumulates over long sequences (whether input or output), so looking only at individual benchmark numbers is not enough.


## Prerequisites

- [[Mixed Precision Training]] → [[Arithmetic Intensity]] → (this concept)

[[Mixed Precision Training]] provides the **numerical intuition** for low precision (dynamic range, overflow, which quantities must stay in high precision), and [[Arithmetic Intensity]] explains **why it is worth it**: decode is memory-bound, so moving fewer bytes translates directly into higher effective bandwidth; prefill is compute-bound, and low-precision [[Tensor Cores]] give near-linear throughput. **Both cases are about 2×, but for completely different reasons**; without the yardstick of intensity, you would conflate the two.

## Variants / taxonomy

| Tier | Typical bit width | Requires retraining | Use case |
|---|---|---|---|
| **QAT** (quantization-aware training) | int8 / int4 | ✓ | On-device deployment, with a fine-tuning budget |
| **PTQ** naïve | int8 | ✗ | Simple and fast, moderate precision loss |
| **GPTQ** | int4 | ✗ | Layer-by-layer quantization + error compensation |
| **AWQ** (activation-aware) | int4 | ✗ | Keeps large-activation channels in high precision, the mainstream choice after GPTQ |
| **Low-precision training** | fp8 / fp4 (NVFP4) | — | Avoids precision drift from the very start of training |

- **The insight of AWQ is heavy-tailed importance**: a few activation channels have values far larger than the others, and the weights on them affect accuracy the most → keep those in fp16 and the rest in int3/int4. The same phenomenon holds generally for the importance distribution across attention heads, layers, and parameters.
- **The first and last layers are the most sensitive** (the embedding affects everything downstream, and the last layer directly perturbs the sampling distribution), so a mixed schedule of "int4 in the middle + bf16 for the first and last layers" is common; **KV cache quantization is also much harder than weight quantization**, and is better handled at training time.
- **Hardware threshold**: FP8 is already the production standard (Hopper+); FP4 requires Blackwell and is mainly used in MLPs rather than attention, since the large number of accumulation operations in attention amplifies low-precision error.

## vs.

- **vs. pruning / distillation**: quantization is "the same architecture, fewer bits"; pruning is "a smaller architecture" (NVIDIA Minitron 15B→8B prune + distill saves about 10× compared with training from scratch, but it can only amplify existing capabilities, not create new ones out of thin air). Both share the same heavy-tailed observation and are often stacked. See [[Model Distillation]].
- **vs. [[Speculative Decoding]]**: quantization is lossy, speculative decoding is lossless; moreover, the small model produced by quantization can in turn serve as the draft, so that the unquantized target benefits indirectly.
- **vs. [[Mixed Precision Training]]**: that is a choice of numerical format during training (in service of convergence and stability), whereas quantization is compression at deployment time (in service of bandwidth and GPU memory). fp8/fp4 training is where the two converge.

## Related

- [[KV Cache]] · [[Inference Efficiency]] · [[HBM]] · [[Tensor Cores]]
- [[Speculative Decoding]]: the complementary lossless tier
- [[Mixed Precision Training]] · [[Model Distillation]] · [[NVIDIA]] (it sets the hardware threshold for FP8/FP4)
- [[Finite Scalar Quantization (FSQ)]]
- [[Layer Skipping]]
- [[Token Pruning]]

## Appears in

- [[CS336 L10 - Inference Optimization and KV Cache]]
- [[CS25 L08 - Production-Grade Inference Serving]]
- [[QE Neural Networks - Week 8]]: ECE/CS 559 Fall 2026 Week 8: training and adapting foundation models (SFT / LoRA / DPO / RAG)

## Next

- [[KV Cache]]: the hardest and most valuable target for quantization: the KV cache is often larger than the parameters (Llama-2 13B / S=1024 / bs=64 is about 53.7 GB vs 26 GB of parameters), but it is much harder to quantize than the weights.
- [[Model Distillation]]: the "smaller architecture" route for comparison; it shares the same heavy-tailed observation with quantization, and the two are often stacked.
- [[Speculative Decoding]]: the key contrast: quantization is lossy, speculative decoding is lossless; moreover, the quantized small model can be used directly as the draft, so the two are not mutually exclusive.
