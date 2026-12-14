---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_08_serving_transformers_claude]]"
authors: Charles Frye (Modal)
venue: Stanford CS25 (Transformers United) V6
date:
tags: [course, inference, serving, observability, gpu]
updated: 2026-08-03
---

## TL;DR

Charles Frye of Modal lectures on the engineering practice of serving. The main line of argument is the confluence of a business judgment and a physical fact: **training is a cost center, inference is a revenue center** (even pure training teams cannot escape it — the flops spent on RL rollouts may exceed those of pre-train), and every inference optimization grows out of the hard constraint that the decode phase performs "only 2–3 floating-point operations per byte". The priority order that follows is counterintuitive: first define the workload clearly and build up observability, then apply the two order-of-magnitude levers of speculative decoding and quantization, and **hand-writing GPU kernels comes last**.

## Key contributions / claims

- **Three application archetypes determine three kinds of SLO**: chatbot plus (a human is waiting; the SLO is tokens/s/user), background agents (no human is waiting; the SLO is time-to-last-token, with budgets from seconds to hours), and data processors (the consumer is a database; the SLO is mega tokens per dollar). The choice of engine and hardware is downstream of the SLO, not the other way around.
- **The workload has to be pinned down with a set of metrics**: QPS (outside the engineer's control, strongly seasonal), input/output token distributions (output is notoriously hard to estimate, because EOS is a statistical rather than a deterministic quantity), prefix reuse (often determined by the system prompt at the harness layer rather than by the user), TTFT, TPOT, and single-replica capacity. For a single replica, bracket the curve with two extremes: serial `1/mean_latency` and fully concurrent `N/total_time`.
- **Efficiency-bound vs capability-bound is the watershed for model selection**: in the former, intelligence is already sufficient and cost is the driver, open-source models dominate, and 1B–50B fits on a single GPU; in the latter, the only options are scale + multi-GPU, multi-node. The turning point has come in the last 3–6 months — fine-tuned open-source models are beginning to catch up with proprietary models in capability-bound scenarios.
- **The heart of an inference engine is the scheduler** (it must have the next batch ready before the GPU finishes the current one); the differences among the three lie more in governance and culture than in algorithms: vLLM has open governance and is the general-purpose first choice; SGLang is aggressive (the origin of RadixAttention); TRT-LLM is a compiled runtime, suited to small models and small batches.
- **Speculative decoding is currently the largest single lever, and it is lossless**: Metropolis-Hastings-style rejection sampling guarantees that the output distribution is exactly identical to sampling directly from the target; the speculator roadmap runs from n-gram → MTP (multi-head prediction at training time, which, unusually, puts the training team and the inference team on the same side) → Eagle (uses the target's **shallower-layer** hidden states, because shallow layers are more informative about the more distant future) → Dlash (a diffusion LM as speculator, with higher arithmetic intensity and no prefill/decode split). An application-specific draft model pushes the speedup from 2× to 6× — a gap on the level of "can it go into production or not".
- **Quantization gives about 2× for both kinds of bottleneck**: memory-bound workloads move fewer bytes, while compute-bound workloads benefit from the near-linear throughput of lower-precision tensor cores. FP8 is already the production standard (Hopper+), while FP4 requires Blackwell and is mainly used in MLP rather than attention (accumulated error); long sequences are more fragile, so evaluation must be done at the application layer rather than by looking only at benchmarks. **KV cache quantization is harder than weight quantization and is best handled at training time.**
- **Three counterintuitive lessons from production operations**: ① the mean time to failure of an H100 is measured in days/weeks (fortunately replicas are independent, so this is easier to deal with than in training); ② the most common model quality bug may be in the tokenizer / chat template — so logs should record **token IDs and not just strings**, since Unicode-level bugs are completely invisible in the strings; ③ **GPU power draw is a zero-cost proxy for utilization**: a slow replica drawing only 2 kW instead of the expected 3 kW immediately points to a straggler.
- **Cold start is the real bottleneck for elastic scaling**: vLLM / SGLang startup requires several minutes of JIT (CUDA graph capture, torch.compile). The solution is to save the "running process" back to storage as a data structure (CRIU + CUDA checkpoint), combined with a warm buffer and filesystem lazy loading/prefetching. By comparison, kernel optimization yields only percentage-level gains — Modal used py-spy and got >10% by caching a single pointer in a Python dict.

## Related topics

- Entities: [[Stanford University]] · [[NVIDIA]] · [[Qwen Team]] · [[PyTorch]]
- Concepts: [[Inference Efficiency]] · [[KV Cache]] · [[HBM]] · [[Tensor Cores]] · [[CUDA]] · [[Mixed Precision Training]] · [[Reinforcement Learning from Verifiable Rewards]]
- [[Quantization]]
- [[Speculative Decoding]]
- [[vLLM]]

## Related sources

- The systems theory side of the same problem (arithmetic intensity, KV cache formulas, the GQA/MLA family, the mathematics of rejection sampling): [[CS336 L10 - Inference Optimization and KV Cache]] — the author of the lecture notes explicitly points out that the two lectures are complementary, and only together do they form a complete panorama of inference.
- [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]] (inference systems + kernel perspective)
- Adjacent lecture in the same course: [[CS25 L09 - Natively Multimodal Intelligence]]

> For the engine comparison table, logging checklist, and terminology quick-reference table, see the original at `source_path`.
