---
type: entity
category: person
aliases: [Dan Fu, Daniel Y. Fu]
domains: [LLM & Deep Learning]
tags: [person, inference, gpu-kernels, architecture, together-ai]
updated: 2026-08-03
sources: 1
---
**Dan Fu** —— Co-founder of Together AI and Assistant Professor at [[UC San Diego]], guest lecturer for CS336 Spring 2026. His core creed in one sentence: **if you understand inference and the underlying GPU kernels, you can produce full-stack innovation from the algorithm all the way down to the system** —— both of his research projects are products of "thinking upward from the hardware", rather than having an algorithm first and then looking for ways to accelerate it.

## Key Facts

- **Represents two institutions at once**: he stated explicitly in the lecture "I'm here representing two organizations... UCSD... Together". The mega kernel is a collaboration between [[Stanford University]] × Together AI; PARSE comes from his lab at UCSD.
- **Macro-level argument**: GPUs are the new oil —— but fuel needs an engine to become motive power, and GPUs need an inference engine to become intelligence. He contrasts the 1898 New York horse manure crisis (conclusion: "there is no solution, we just have to put up with it") with the number of automobiles surpassing horses in 1912, to show that the inflection point arrives faster than the meeting minutes suggest; his own "1912 moment" was when he began using LLMs to write most of his code, a year before the lecture.
- **Prefill and decode are two fundamentally different kinds of computation**: prefill is compute-bound (like the forward pass in training), while decode is memory-bandwidth-bound (each step pulls the entire set of model weights from [[HBM]] only to emit a single token). Followed downstream, this difference leads to disaggregated deployment; followed outward, it leads to the market for decode-specialized chips (Groq LPU / Cerebras).
- **[[KV Cache]] management is isomorphic to classical OS virtual memory**: GPU → CPU → SSD tiered scheduling + LRU eviction, with prefix sharing avoiding redundant computation (see [[Prompt Caching]]).
- **Cache-aware prefill-decode disaggregation**: a practical optimization at Together AI that routes requests according to cache hotness, **yielding about 40% more throughput for two lines of routing code**, and complementary to continuous batching.
- **Mega kernel**: GPU idling during the decode phase stems from the one-kernel-per-operation paradigm (launch/teardown gaps + tail effects leave a large number of SMs idle); after cross-operation fusion + SM-level scheduling, it reaches about **72% memory bandwidth utilization** on an H100. It is more aggressive than [[Kernel Fusion]] —— what gets fused are operations of **different types**, such as attention / norm / linear layers.
- **Thunderkittens**: a CUDA framework developed to implement the mega kernel, which he described as "almost like [[Triton]] except more low-level", using a virtual shared memory system + instruction-level abstractions. The cost is extremely high: one person-year covers only one type of hardware, two or three models, and a limited range of batch sizes; Together AI is trying to automate it with compilers.
- **PARSE** (UCSD lab, led by student Hayden, in collaboration with Zachary and Taylor): uses a **dynamical systems perspective** to identify the root cause of training instability in loop transformers —— the **spectral radius of the recurrence matrix $A$ is unconstrained**, so activations explode after exponentiation and cause loss spikes. The solution is not to add norm hacks, but to borrow from [[State Space Model (SSM)]] theory and reparameterize $A$ as a negative diagonal matrix, forcing $\rho(A) < 1$. At a learning rate of $6\times10^{-4}$, which makes other loop transformers collapse outright, PARSE still trains stably.
- **PARSE's scaling law points to an overlooked dimension**: when increasing training data, one should **increase recurrence at the same time**; yet the recurrence of all mainstream LLMs today is always 0 —— meaning that existing models may all be stuck at suboptimal points. See [[Scaling Laws]].
- **Small recurrent models pay dividends on the inference side**: fewer parameters → more room for the KV cache and less multi-GPU communication; a sufficiently small recurrent block can even reside permanently in on-chip memory (such as the 250 MB of the Groq LPU), bringing nonlinear speedups —— this is precisely the closed loop of "deriving the architecture backward from inference".
- **Production experience**: bugs in large-scale inference all hide in extremely low-probability events, which are bound to trigger once the token volume is large enough, and the symptoms are completely disconnected from the root cause —— the example he gave was "the model suddenly outputs Chinese", which, when traced down, turned out to be just a kernel off-by-one.

## Related

- [[UC San Diego]] · [[Stanford University]]
- [[Inference Efficiency]] · [[KV Cache]] · [[Prompt Caching]]
- [[Triton]] · [[Kernel Fusion]] · [[CUDA]] · [[HBM]]
- [[State Space Model (SSM)]] —— the theory PARSE borrows for stabilization
- [[Scaling Laws]] —— recurrence as a third scaling axis

## Appears in

- [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]]
