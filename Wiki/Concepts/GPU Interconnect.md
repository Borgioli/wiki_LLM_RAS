---
type: concept
aliases: [GPU interconnect, Interconnect bandwidth, Interconnect, NVLink, InfiniBand]
domains: [LLM & Deep Learning]
tags: [systems, distributed-training, hardware, bandwidth, parallelism]
updated: 2026-08-03
sources: 1
---
**GPU interconnect** refers to the communication channels that stitch multiple GPUs into one "logical machine": NVLink / NVSwitch within a node, InfiniBand across nodes, and Ethernet / RoCE across pods. Together they form a **bandwidth ladder**, and this ladder is the physical premise of all parallelism strategies.

## Why It Matters

Remember these four numbers (the ladder from CS336 L07 that you "can remember for life"): [[HBM]] ~8 TB/s (B200) → NVLink 5 ~1.8 TB/s → InfiniBand ~50 GB/s → old-style Ethernet ~200 MB/s. Within a node is about 4× slower than HBM, and across nodes is about 36× slower again than within a node. **Each step is not a gentle slope but a cliff.**

**Counterfactual**: if you cannot work out this communication bill, choosing the wrong parallelism scheme on 1024 H100s can drag MFU from 50% down to 5% — ten times the electricity, money, and time burned for nothing. The most concrete example is tensor parallel: column-sliced TP has to all-gather activations in every layer's forward pass, and with B=128 / D=1024 / L=32 that is about 16 MB per step. Over NVLink it takes about 9 µs, which is tolerable; over InfiniBand about 320 µs; over Ethernet about 80 ms, which makes it completely unusable. **"TP is confined within a node" is a physical fact that falls out of the calculation, not a mere convention.**

Another practical reminder: the measured bandwidth of collectives is far below the nominal hardware figure — the single-rank effective bandwidth of all-reduce measured in class on an NVLink cluster was about 400 GB/s, whereas the nominal value is 1.8 TB/s. Use measured values for napkin math.


## Prerequisites

- [[HBM]] → [[Arithmetic Intensity]] → (this concept)

First build intuition for the "on-chip SRAM ↔ HBM" level, then push the same yardstick one level outward to "card ↔ card". **This translation is the most valuable thing on this page** — the bandwidth ladder runs HBM ~8 TB/s → NVLink ~1.8 TB/s → InfiniBand ~50 GB/s → Ethernet ~200 MB/s, each step is not a gentle slope but a cliff, and judging whether a given communication pattern is tolerable still uses the same intensity method.

## Variants / Lineage

- **PCIe**: the ceiling for home setups (PCIe 7.0 ×16 ≈ 242 GB/s); across machines the only option is Ethernet ≈ 200 MB/s — the hardware level of "two friends jointly training a model".
- **NVLink / NVSwitch**: within a node, typically 8 cards, with native RDMA support.
- **InfiniBand**: across nodes, designed for HPC from the start, with native RDMA.
- **RoCE** (RDMA over Converged Ethernet): enables RDMA on ordinary Ethernet too, is cheaper than InfiniBand, and has been adopted at scale by [[Meta AI]] and others (the [[LLaMA]] series may well have been trained with it).
- **RDMA itself**: the traditional path goes GPU → PCIe → CPU → kernel socket buffer → TCP packetization → NIC, with every step involving a copy plus CPU intervention; RDMA lets one GPU directly read and write a remote GPU's memory without ever disturbing the CPU.
- **NVL72** (GB200/GB300): 8 GPU/tray × 9 trays = 72 cards in a single NVLink domain, expanding the physical boundary of a "node" by 9 times. **This is hardware acting as an enabler for algorithms** — the upper limit of TP is pushed from 8 cards to 72, and only then does the more aggressive sequence parallel have room to be useful.
- **NCCL**: detects the topology → chooses ring or tree → launches the communication kernel (which also occupies SMs) → manages synchronization. Ring/tree is an implementation detail, but it is precisely what allows all-reduce to maintain high bandwidth at large world sizes.

## vs.

- **vs. [[HBM]] bandwidth**: the same tension of "compute is always far from data", just with a different layer of pipe — within a single card, fusion/tiling is dodging HBM↔SM; across multiple cards, what is being dodged is the interconnect. The [[Arithmetic Intensity]] way of thinking carries over directly, only with the object of comparison changed from HBM to the interconnect.
- **vs. [[Collective Operations]]**: collectives are the programming model (the way you speak), while the interconnect is the hardware (how the machine turns words into bytes). The cost of the same all-reduce differs by three orders of magnitude across different interconnects.
- **vs. [[3D Parallelism]]**: parallelism strategies are **downstream** of the interconnect ladder — [[Tensor Parallelism]] stays inside the NVLink domain, [[ZeRO Optimization]] / FSDP goes across nodes over InfiniBand, and pipeline parallel is the most tolerant of slow links because it only needs point-to-point, one-dimensional chain topology (the first choice for decentralized training), so it can even run across pods.

## Related

- [[Collective Operations]] · [[3D Parallelism]] · [[Tensor Parallelism]] · [[Sequence Parallelism]]
- [[ZeRO Optimization]] · [[HBM]] · [[Arithmetic Intensity]]
- [[NVIDIA]] — supplier of NVLink / NVSwitch / NVL72 / NCCL
- [[TPU]] — an alternative interconnect route (torus topology)
- [[Data Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS336 L07 - Intro to Parallelism and Collective Communication]]

## Next

- [[Collective Operations]] — the programming-model side: the way you speak, and how many bytes each way of saying it has to move.
- [[Tensor Parallelism]] — the first hard consequence of the ladder: TP has to all-gather activations at every layer; 16 MB takes about 9 µs over NVLink, which is tolerable, and about 80 ms over Ethernet, which is unusable. **"TP is confined within a node" is something you calculate, not a mere convention.**
- [[3D Parallelism]] — parallelism strategies as a whole are a downstream product of the interconnect ladder.
