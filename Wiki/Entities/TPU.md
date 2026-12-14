---
type: entity
category: system
aliases: [TPU, Tensor Processing Unit]
domains: [LLM & Deep Learning]
tags: [entity, hardware, accelerator, systolic-array, systems]
updated: 2026-08-03
sources: 1
---
**TPU (Tensor Processing Unit)** is Google's dedicated ML accelerator. CS336 L05 covers it not to teach TPU programming (Tatsu says explicitly that "the vast majority of people will still be writing code on GPUs after this course"), but to show one thing: **if the design goal is fixed, what hardware naturally converges to**.

## Key Facts

- **It is convergent evolution with the GPU**: as long as the goal is an "energy-efficient ML accelerator", you end up with roughly the same thing no matter where you start: dedicated matmul units, a two-tier fast/slow memory, and a lightweight controller. Tatsu's one-line summary: **"At the single-chip level, GPUs and TPUs are almost the same thing, because their job is to multiply matrices; the real difference is across multiple cards (networking)."**
- ⚠️ **Terminology trap (must remember)**: "tensor core" refers to completely different things on the two sides: on a GPU it is the matmul circuit (see [[Tensor Cores]]), while on a **TPU it is the processor equivalent to an SM**. You must check the context when you encounter this term.
- **Correspondence**: GPU SM ↔ TPU tensor core; GPU tensor core ↔ TPU **MXU** (Matrix multiply Unit, both are systolic arrays); [[HBM]] ↔ HBM (same name); L1 / shared memory ↔ SMEM (scratchpad, both SRAM); L2 is faster on the TPU (a different trade-off). The GPU's SP and **warp have no equivalent on the TPU**: the TPU works directly in units of blocks, so it also has no problems such as control divergence.
- **The difference in order of magnitude looks absurd but is actually reasonable**: the H100 has 132 SMs / 528 tensor cores, while the TPU v5p has only **2 tensor cores / 8 MXUs**. The answer lies in size: a single MXU may be a 128×128 or even larger systolic array, **performing tens of thousands of MACs simultaneously in one cycle**. The two approaches have similar peak FLOP/s; what differs is flexibility.
- **The systolic array is the soul of the TPU**: a two-dimensional MAC grid with data flowing across it (weights, activations, and partial sums each travel in their own direction). Every cycle, all nodes compute simultaneously and pass the results to their neighbors, and **weights and activations are reused in a loop within the array, barely touching SRAM**. This is exactly why its energy efficiency is extremely high. The cost is that **you get no benefit if the shapes are wrong**: when a matrix is smaller than the side length of the array, most of the MAC units sit idle.
- **It forces you to do large matmuls**: Tatsu mentioned that in one of his own papers, the batch size sweep **could only go down to 64 and had to stop there**, because the TPU's tensor core rejects inputs with dimensions smaller than 64. By contrast, a GPU consists of many small units and can handle both 64×64 and 4096×4096: "GPUs give you more flexibility; TPUs are more efficient on the workloads that fit into them."
- **Reading recommended by the course**: Google's *"How to Scale Your Model"* (originally called the TPU book; a GPU section was added after it turned out that the core concepts also hold on GPUs); the first TPU paper is Jouppi+ 2017 *"In-Datacenter Performance Analysis of a TPU"*.
- **An open porting question** (food for thought after class): the TPU has no warps and no control divergence, but it has the systolic array's "input dimension ≥ 64" constraint. Which [[Flash Attention]] tricks can be transferred directly, and which need to be redesigned?

## Related

- [[Tensor Cores]] - same name, different thing; must be read side by side
- [[HBM]] · [[GEMM]] · [[Arithmetic Intensity]] · [[FLOPs]]
- [[NVIDIA]] · [[CUDA]] - the GPU-side counterpart
- [[Flash Attention]] · [[Mixed Precision Training]] · [[Inference Efficiency]]
- [[Google DeepMind]] · [[Tatsunori Hashimoto]]

## Appears in

- [[CS336 L05 - GPU and TPU Architecture]]
