---
type: concept
aliases: [Multimodal Large Model, Vision-Language Model, VLM, LVLM]
domains: [LLM & Deep Learning, Robotics]
tags: [concept, multimodal, vlm, architecture, evaluation]
updated: 2026-11-30
sources: 8
---
A **Vision-Language Model (VLM)** is a model that first converts images/video into tokens and then feeds them into a language model, so that it can understand and converse about visual input. [[CS336 L17 - Multimodal Models]] compresses the whole thread into one sentence: **a [[Transformer]] only consumes tokens, so every non-text modality must first be turned into tokens — yet pixels themselves carry no semantics, and a token must be a "semantic unit".**

## Why It Matters

It is the gateway through which "web-scale semantic priors" enter every other task. Architecturally this question has already converged: SOTA VLMs are essentially all **decoder-only models with a pretrained LLM as the backbone**, rather than encoder-decoders trained from scratch (the assessment of the current state given by a survey of evaluation covering 38 benchmarks).

**What happens without it**: the entire [[Vision-Language-Action Model (VLA)]] line does not hold up — a VLA is by definition "a large-scale pretrained VLM as the backbone, with the action modality injected". Without VLMs, one could only learn objects, language and common sense from scratch out of robot trajectories, and robot data is several orders of magnitude scarcer than internet image-text data. Conversely, it also brings costs with it: the evaluation survey explicitly points out that **VLMs have introduced into robotic systems types of risk that robots did not previously have** — jailbreaking, reward hacking, and [[Hallucination|hallucination]] (referring to objects that do not exist in the scene); in embodied settings hallucination has physical consequences, yet no benchmark evaluates it on its own.

**Evaluation is the most backward link**: all 38 benchmarks test perception and understanding, and **not one tests the closed perception-action loop**; they cover 57+ tasks but rely heavily on the multiple-choice format, which correlates weakly with real capability.


## Prerequisites

- [[Transformer]] → [[CLIP]] → [[Large Language Model]] → (this concept)

[[CLIP]] is a link that cannot be skipped, because **it is still the visual front end of mainstream VLMs to this day** (or its successor SigLIP) — still so five years after its release. Without understanding how a contrastive two-tower model squeezes images and text into the same space, one cannot understand what exactly the $W$ in [[LLaVA]]'s "vision encoder + linear projection $W$ + LLM" template is aligning.

## Variants / Lineage

- **The contrastive two-tower starting point**: [[CLIP]] ($n\times n$ similarity within a batch and bidirectional cross-entropy, so the loss is strongly coupled to batch size and requires huge batches of ~32K) → **SigLIP** replaces softmax with pairwise sigmoid binary classification, decoupling the loss from batch size (CLIP trained for 10 days on 256 TPU v3 chips vs. SigLIP for 5 days on 32 TPU v4 chips).
- **The injection template**: [[LLaVA]] established the standard form — vision encoder + linear projection $W$ + LLM, with two-stage training (first freeze both ends and train only $W$ for alignment, then train $W$+LM for instruction tuning). **AnyRes** uses tiling to resolve the conflict between fixed resolution and OCR accuracy, at the cost of a token explosion, which in turn calls for modality balancing. Three generations of [[Qwen-VL]] pushed this route to its limit: v1 compressed images into a fixed 256 → v2 true dynamic resolution + **MRoPE** → v3 SigLIP-2 + 256K context + **interleaved MRoPE** (all three axes get the full frequency spectrum).
- **The discrete route and its bill**: Chameleon uses [[VQ-VAE]] to quantize images into discrete tokens that share a space with text (enabling generation), but discretization inevitably loses information and training is unstable (requiring QK Norm + z-loss), with OCR suffering in particular. Transfusion compromises: within the same transformer, text goes through causal attention + CE, while image segments keep a continuous VAE representation and go through bidirectional attention + diffusion; [[Mixture-of-Transformers (MoT)]] further splits the FFN/QKV parameters by modality while sharing self-attention.
- **A repeatedly confirmed asymmetry** ([[CS25 L09 - Natively Multimodal Intelligence]]): **understanding → generation transfers, generation → understanding does not**.

## vs.

- **vs. [[Vision-Language-Action Model (VLA)]]**: VLA = VLM backbone + action modality. The output of a VLM is ultimately **text**, whereas the output of a VLA is **actions** (discrete tokens / diffusion / flow head). The [[RT-2]] route is precisely "tokenize actions and then jointly fine-tune the VLM".
- **vs. [[World Model]]**: this is the line drawn by [[CS25 L02 - JEPA and World Models]] — VLM/VLA learn an observation-language-action **mapping** and have not internalized "the consequences of actions"; a world model is an action-conditioned $x_{t+1}=f(x_t,a_t)$ simulator. The two solve problems at different levels, and a world model can in turn serve as an evaluator for a VLA.
- **vs. omni model**: the dividing line in [[CS25 L09 - Natively Multimodal Intelligence]] is clear-cut — multimodal input + **text output** = today's mainstream VLM products; only those that can also **generate** images/audio are called omni models, and the latter carry two additional research questions (how to enable non-text generation, and whether understanding and generation transfer to each other).
- **vs. [[CLIP]] / [[Vision Transformer (ViT)]]**: these two are **parts** of a VLM rather than concepts at the same level. ViT is the tokenizer for images (for `ViT-L/14@336px`, one image = 576 visual tokens); CLIP is a contrastive two-tower **encoder** that does not generate text itself and only provides image-text aligned embeddings. A VLM plugs it (or SigLIP) into the LLM as the visual front end — five years after its release it is still the mainstream front end.

## Related

- [[CLIP]] · [[LLaVA]] · [[Qwen-VL]] · [[Vision Transformer (ViT)]] · [[VQ-VAE]] · [[Mixture-of-Transformers (MoT)]] — parts and representative works
- [[Vision-Language-Action Model (VLA)]] · [[RT-2]] · [[Affordance]] — the payoff on the robotics side
- [[Hallucination]] · [[Agent Evaluation]] · [[Visual Language Navigation]] — risks and evaluation
- Upstream: [[Large Language Model]] · [[Foundation Model]] · [[Contrastive Learning]] · [[Tokenization]] · [[Transformer]]

## Appears in

- [[CS336 L17 - Multimodal Models]]
- [[CS25 L09 - Natively Multimodal Intelligence]]
- [[Survey 08 - Evaluation and Perception]]
- [[Survey 02 - VLA Models]]
- [[Survey of VLA Papers]]
- [[RM L22 - Foundation Models and LLM Planning]]
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — SurgVLM / Surg-R1 are built on Qwen2.5-VL

## Next

- [[Vision-Language-Action Model (VLA)]] — the direct successor: the output changes from text to actions, and the rest of the skeleton is carried over as is.
- [[Hallucination]] — the item most worth pursuing from this page's vs. section: VLMs have brought hallucination into robotic systems, and in embodied settings hallucination has physical consequences, yet no benchmark evaluates it on its own.
- [[VQ-VAE]] — the technical foundation of the discretization route (Chameleon / Transfusion), and also the testing ground for the asymmetry "understanding → generation transfers, the reverse does not".
