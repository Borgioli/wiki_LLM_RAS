---
type: entity
category: system
aliases: [VIMA, VIMA-Bench, Robot Manipulation with Multimodal Prompts]
domains: [Robotics]
tags: [entity, VLA, multimodal-prompt, manipulation, benchmark]
updated: 2026-08-03
sources: 3
---
**VIMA** is a robot manipulation Transformer that supports **multimodal prompts**: it expresses a range of tasks, including rearrangement, few-shot imitation, novel concept grounding and visual constraints, uniformly as **interleaved text-image token sequences**, thereby reducing them to a single "prompt-conditioned action" sequence modeling problem.

## Key Facts

- **The core observation is the core contribution**: these seemingly different tasks differ only in which modalities are mixed into the prompt, not in requiring a different model. After unification, "teaching a new task" becomes "writing a new prompt".
- **Architecture choice**: **object-centric encoding** ([[Object-Centric Representation]]) rather than whole-image patches, with a Transformer backbone; the family of model sizes spans **2M ~ 200M** parameters. It is a typical early VLA configuration: CNN/ViT encoder + Transformer + discrete 256-bin action tokens (see [[Action Tokenization]]).
- **VIMA-Bench and the four-level zero-shot generalization protocol**: it ships with an evaluation graded by generalization difficulty, scoring up to **2.9×** higher than the baselines; **with only 1/10 of the data it still outperforms the strongest variant**. Data efficiency was its most persuasive number at the time.
- **Position in the lineage**: the three-stage division by Cornell / HKUST places it in **Foundational Integration (2022–23)**, the same generation as RT-1, RT-2 and Gato; the genealogy map in the unified understanding survey of manipulation draws it as **RT-1 → VIMA**. Only the two later stages (OpenVLA / Octo / π₀ in 2024, TinyVLA / FAST in 2025) shifted to diffusion / flow action heads and hierarchical architectures.
- **Positioning within the NVIDIA stack**: listed alongside [[GR00T N1]] and FLARE as the three representatives of "robot foundation models"; also assigned to the "LLM/VLM-as-designer" closed loop, using a [[Vision-Language Model (VLM)|VLM]] as the high-level reasoning module (complementary to the approach of Eureka and Voyager, which use LLMs to generate reward/skill code, see [[Eureka]], [[Voyager]]).
- **The methodological legacy it left is the benchmark rather than the model**: the NVIDIA survey criticizes most papers for lacking systematic OOD evaluation across environments / seeds / lengths, and names **VIMA-Bench** (together with NitroGen and DreamGen-Bench) as one of the **few exceptions**. When VIMA is cited today, it is often for its evaluation protocol.

## Related

- [[Vision-Language-Action Model (VLA)]] · [[Action Tokenization]] · [[Object-Centric Representation]] · [[Transformer]]
- [[GR00T N1]] · [[NVIDIA]] · [[NVIDIA GEAR]] · [[OpenVLA]] · [[Open X-Embodiment]]
- [[In-Context Learning]] · [[Imitation Learning]] · [[Foundation Model]] · [[Vision-Language Model (VLM)]]
- [[Eureka]] · [[Voyager]] · [[LIBERO]]

## Appears in

- [[Survey of NVIDIA Papers]]
- [[Survey 02 - VLA Models]]
- [[Unified Robot Manipulation Survey - Paper Genealogy Map]]
