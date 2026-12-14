---
type: entity
category: system
aliases: [vLLM]
domains: [LLM & Deep Learning]
tags: [entity, inference, serving, open-source, systems]
updated: 2026-08-03
sources: 1
---
**vLLM** is currently the most widely adopted open-source LLM inference engine. It comes from [[UC Berkeley]] and made its name with **[[PagedAttention]]**. In CS25 L08, Charles Frye (Modal) lists it as the "general-purpose default": its governance is open (hosted under the Linux Foundation, similar in character to Postgres / PyTorch), which suits engineering teams that need a stable upstream.

## Key facts

- **Signature technique: PagedAttention** (Kwon+, SOSP 2023): it brings the OS's virtual memory + paging directly into [[KV Cache]] management: fixed-size blocks + a page table eliminate internal and external fragmentation and make prefixes shareable (copy-on-write). It is **24×** faster than native HuggingFace inference and unified the open-source serving toolchain almost overnight. In the authors' own words, it is "moving the virtual memory from OS textbooks over here".
- **The other half is the scheduler**: Charles's judgment is that **the scheduler is the heart of an inference engine**: it must have the next batch ready before the GPU finishes running the current one. The engine is structured in three layers: server (tokenization / detokenization, CPU-intensive) → scheduler process (decides on the CPU who goes onto the GPU and when, and how batches are formed) → GPU compute layer. Continuous batching (step-level scheduling: evict as soon as a request finishes, inject as soon as a new one arrives) is already the de facto standard in modern engines.
- **Its differences from peers lie more in governance and culture than in algorithms**: SGLang is open source but has closed governance, a startup culture, and aggressive performance (RadixAttention comes from it; it uses a radix tree to index shared prefixes and does better on agentic workloads). TensorRT-LLM is NVIDIA's C++ compiled runtime, locked to NVIDIA GPUs, and suited to small models and small batches. RadixAttention and PagedAttention are not mutually exclusive; modern serving often uses paging to manage memory + radix to manage reuse.
- **Its real bottleneck is cold start**: vLLM / SGLang startup requires several minutes of JIT (CUDA graph capture, torch.compile), and this is the true chokepoint for elastic scaling. The solution is to treat the "running process" as a data structure and save it back to storage (CRIU + CUDA checkpoint), combined with a warm-up buffer and lazy loading from the filesystem. By comparison, kernel optimization yields only percentage-level gains.
- **Learning entry points**: simplified implementations such as mini-vllm / nanoVLLM are used to understand engine architecture.
- **The reason it exists is that the workload is different**: carrying a training system straight over to inference is bound to be suboptimal. The training side emphasizes maximum single-step throughput, while the inference side emphasizes dynamic scheduling + reuse + memory management, and its engineering aesthetic is closer to that of classic OS / DB systems.

## Related

- [[PagedAttention]]: vLLM's signature, and the source of its fame
- [[KV Cache]] · [[Inference Efficiency]]: the object it manages and the goal it serves
- [[Speculative Decoding]]: in Charles's view the largest single lever today, orthogonal to the engine layer
- [[Quantization]]: another lever of about 2×; within it, KV cache quantization is harder than weight quantization and is best handled at training time
- [[UC Berkeley]] · [[Large Language Model]]

## Appears in

- [[CS25 L08 - Production-Grade Inference Serving]]
