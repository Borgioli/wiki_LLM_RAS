---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_09_multimodal_claude]]"
authors: Victoria Lin (Thinking Machines)
venue: Stanford CS25 (Transformers United) V6
date: 2026
tags: [course, multimodal, omni-model, diffusion, architecture]
updated: 2026-08-03
---

## TL;DR

In this closing lecture of CS25 V6, the speaker is a practitioner deeply involved in omni model development, so the focus is not "which multimodal models exist" but **the trade-offs behind architectural choices and the unsolved problems**. The whole lecture follows one main thread: turning any modality into tokens + global autoregression makes it possible to transfer, wholesale, the entire set of principles that LLMs have accumulated (prompting, instruction following, CoT, MoE scaling) -- and then, in the three steps Chameleon → Transfusion → MoT, it dismantles layer by layer the "overly rigid" assumptions in this thread. It lands on a counterintuitive empirical finding: transfer between understanding and generation is **one-way**.

## Key Contributions / Claims

- **"Token" is redefined**: tokens here need not be discrete; continuous vectors count too -- images go through patchify (e.g., 16×16) + encoder, audio is encoded after transforming the waveform, and video is patchified frame by frame and concatenated into a long sequence. Two principles summarize the whole picture: "tokenization across the board" + "globally autoregressive generation".
- **The dividing line between two classes of models**: multimodal input + text output (current mainstream products such as Gemini 3.1 / Qwen 3.7 / Kimi K2.6) vs. **omni models** (which can also generate images/audio). The latter additionally introduce two research questions: how to enable non-text generation, and whether understanding and generation transfer to each other.
- **Chameleon's assumption and where it breaks down**: use [[VQ-VAE]] to quantize patches into a codebook, unifying all modalities as cross-entropy next-token prediction. It was the first to show that training interleaved text-image from scratch **need not sacrifice text capability**; but the information loss from discretization leaves image understanding significantly behind continuous encoding (SigLIP), and the token efficiency of generation is also no match for diffusion/flow-matching.
- **Transfusion's stitching together**: within a single transformer, text uses causal attention + cross-entropy, while image segments retain a continuous VAE representation and use **bidirectional attention** + a diffusion objective, with the two distinguished by the attention mask. At generation time, autoregress to the start of an image → denoise over multiple steps → take the clean image as context and continue autoregressing.
- **The split in representations remains unresolved**: current SOTA omni models often maintain two sets of image representations at once -- SigLIP continuous encoding for understanding and VAE for generation. "One representation that handles both understanding and generation" is an active open problem explicitly named in this lecture.
- **MoT (Mixture-of-Transformers)**: give each modality its own set of parameters for the QKV projections and FFN, with deterministic routing, but **share self-attention across all modalities** to preserve cross-modal information flow. On a 163M→7B scaling ladder, text does not degrade, and non-text generation is substantially better than the dense and 4-expert MoE baselines. The engineering payoff is **asynchronous training**: freeze the existing text parameters, and only add and train image/speech parameters to extend to new modalities.
- **Modality separation only helps generation**: the output of image understanding is ultimately text, so going through the text parameters is better -- MoT's separation is therefore a generation-side matter. BAGEL follows the same idea and demonstrates "think first, then draw" (produce a thinking trace first, then the image), the image counterpart of [[Chain-of-Thought]]; on the robotics side, pi0.7 treats **action as a modality** handled by dedicated parameters.
- **Transfer between understanding ↔ generation is asymmetric**: strong understanding → more accurate detail and information in generation (fewer hallucinations in infographics); but piling on image/video generation training does **not** in turn improve understanding and knowledge-work capabilities. The speaker's explanation is the special nature of language -- language is a highly compressed cognitive abstraction that directly encodes inferences and intent, whereas images/video are passively perceived data; supporting evidence includes human ratings remaining very low even when the image loss has converged (loss improvement ≠ semantic capability improvement), and inter-frame redundancy in video causing "predict the next frame" to degenerate into learning local motion.
- **Assessment of the current state**: digital-information scenarios (text and figures in PDFs, charts, code screenshots, visual agents) are already quite mature; spatiotemporal understanding of the physical world, real-time perception, and robot control are still far off. The next bet is on Interaction Models -- continuous watching, listening and speaking via multi-stream / micro-turns + separate System 1/System 2 tracks.

## Related

- Entities: [[Stanford University]] · [[Meta AI]] · [[Google DeepMind]] · [[Qwen Team]] · [[Qwen-VL]] · [[π₀ (pi-0)]] · [[ChatGPT]] · [[Claude Code]]
- Concepts: [[Transformer]] · [[VQ-VAE]] · [[Denoising Diffusion Probabilistic Models (DDPM)]] · [[Flow Matching]] · [[Chain-of-Thought]] · [[Autoregressive Video Generation]] · [[Vision-Language-Action Model (VLA)]] · [[Embodied Intelligence]] · [[Scaling Laws]] · [[Representation Learning]]
- [[Mixture-of-Transformers (MoT)]]
- [[Thinking Machines]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Vision-Language Model (VLM)]]

## Related sources

- Companion lecture for dimension-by-dimension comparison with the lecture-notes appendix: [[CS336 L17 - Multimodal Models]] -- that lecture is an outside-perspective survey of VLM evolution (CLIP/SigLIP/LLaVA/Qwen-VL, ViT patches, AnyRes, MRoPE), while this one is a practitioner's architectural philosophy; the two complement each other
- Opening lecture of the same season: [[CS25 L01 - Transformer Landscape Overview]]
- Related in architectural lineage: [[CS25 L03 - SSM Trade-offs]], CS336 L04 (attention alternatives)

> For details, see the original text: `source_path`.
