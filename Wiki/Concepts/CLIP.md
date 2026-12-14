---
type: concept
aliases: [CLIP, Contrastive Language-Image Pretraining]
domains: [LLM & Deep Learning]
tags: [concept, multimodal, contrastive-learning, vision-language, image-encoder]
updated: 2026-11-02
sources: 7
---
**CLIP (Contrastive Language-Image Pretraining, Radford+ 2021, OpenAI)** trains two encoders on the (image, text) pairs that occur naturally on the internet, mapping images and text into **a single shared semantic space**: the diagonal of the in-batch n×n similarity matrix holds the positive pairs, and cross-entropy is applied in both directions, image→text and text→image.

## Why it matters

A [[Transformer]] consumes only tokens, while pixels carry no semantics in themselves - so the first hurdle for multimodality is "turning an image into **semantic units**". CLIP's answer is to let **text define the semantics**: when people describe a picture, they talk about high-level content ("a golden retriever playing with a ball on the grass") rather than pixel textures, so image embeddings trained by pairing with text naturally capture semantics. The landmark result: **zero-shot CLIP outperforms a ResNet-50 trained with supervision on 1.2M labeled images**.

**What would happen without it**: image encoders could only rely on supervised labels over fixed categories (the ImageNet route), the semantic space would be sealed off by the label set, zero-shot transfer would be impossible, and direct alignment with an LM's token embeddings even more so - the standard VLM template of [[LLaVA]], "CLIP encoder + one linear projection W + LM", would be out of the question. The factual evidence: five years after CLIP's release, contrastive image-text pretraining (or its SigLIP variant) **is still the mainstream approach to image semantic understanding**.


## Prerequisites

- [[Contrastive Learning]] → [[Vision Transformer (ViT)]] → (this concept)

The two prerequisites each provide half: [[Contrastive Learning]] provides the training objective (essentially 2n n-way classification problems, **so the loss is strongly coupled to batch size and needs a huge batch of ~32K** - this coupling is exactly what SigLIP sets out to break), and [[Vision Transformer (ViT)]] provides tokenization on the vision side. Without the former you will not understand why it is hard to train; without the latter you will not understand what it outputs.

## Key components and costs

- **The objective is essentially 2n n-way classification problems**: after L2 normalization, compute `logits = I @ T.T / temperature`, `labels = arange(n)`, and average the CE from both directions.
- **The loss is strongly coupled to batch size**: the negatives are simply the other samples in the same batch, so a huge batch of about **32K** is required; with small batches the loss itself degrades.
- **Data**: about 500,000 query terms × 20,000 pairs per term ≈ **400 million** (image, text) pairs, **not released**; the open-source reproduction is OpenCLIP + LAION-5B (the latter was filtered using CLIP itself, so there is a bootstrapping aspect).
- **`ViT-L/14@336px`** = Large / 14×14-pixel patches / 336px training resolution → $(336/14)^2 = 576$ visual tokens per image ([[Vision Transformer (ViT)]]). The whole-image vector uses **attention pooling** (the global mean serves as the query for one more round of attention) rather than plain averaging; the text encoder is a [[GPT-2]]-style transformer.
- **Preprocessing is heuristic**: bicubic resizing of the short side to 336 + center crop. The lecturer openly acknowledged that this is the ImageNet-era assumption that "the object is in the center", later superseded by the AnyRes of LLaVA OneVision.
- Training cost: 10 days on 256 TPU v3 chips (compare SigLIP: 5 days on 32 TPU v4 chips, see [[TPU]]).

## vs.

- **vs. SigLIP**: replaces the n-way softmax with **pairwise sigmoid binary classification** (n×n multi-class classification → n² independent binary classifications), which **decouples** the loss from batch size, allows full parallelism, and removes the need for a global softmax across devices. The consequence is that it is clearly better than CLIP at small batches (< 16K) - for CLIP the loss degrades, whereas SigLIP only sees higher variance.
- **vs. [[Vision Transformer (ViT)]]**: ViT is an **architecture** (a tokenizer for images: patch → flatten → linear projection → positional encoding), while CLIP is a **training objective**. The CLIP paper compared ResNet and ViT as image encoders, and ViT won and became the default, but the two are not things at the same level.
- **vs. the [[VQ-VAE]] route (Chameleon)**: CLIP encodes images into **continuous** vectors injected into the LM - strong at understanding, unable to generate; VQ-VAE encodes them into **discrete** tokens that share a space with text - able to generate and aesthetically unified, but discretization inevitably loses information and training is unstable (QK Norm + z-loss are needed to suppress norm growth). The lecturer's judgment was that frontier omni models will most likely go with a continuous encoder + diffusion rather than a purely discrete design.

## Related

- [[Contrastive Learning]] · [[Representation Learning]] · [[Softmax]]
- [[Vision Transformer (ViT)]] · [[LLaVA]] · [[Qwen-VL]] - the three successive downstream steps
- [[VQ-VAE]] · [[Text-to-Image Generation]] - the discrete/generative fork
- [[Foundation Model]] · [[OpenAI]] · [[GPT-2]]
- [[Self-Supervised Learning]]
- [[Vision-Language Model (VLM)]]
- [[Embedding]]

## Appears in

- [[CS336 L17 - Multimodal Models]]
- [[Proving and Improving the PRH with JEPAs]] - appears as the **reference upper bound from paired training**: the 109M good-view text JEPA aligns with DINOv2 (WIT mutual 10-NN .184) better than the CLIP text encoder does (.124), while its zero-pairing FOSCTTM still falls short of CLIP (.018 vs .006). ⚠️ Its web-scale text was generated by LLaVA, and LLaVA sees images through CLIP ViT-L/14, so CLIP's pairing information enters indirectly.
- [[QE Neural Networks - Week 4]] - ECE/CS 559 Fall 2026 Week 4: representation learning (contrastive learning / transfer / CLIP)

## Next

- [[Vision-Language Model (VLM)]] - the direct downstream: CLIP (or SigLIP) remains the vision front end of mainstream VLMs to this day, still so five years after its release.
- [[Embedding]] - cross-modal alignment pushes the requirement of being "comparable within the same space" to the extreme.
- [[Self-Supervised Learning]] - looking back at its place in the lineage: text pairing is itself a form of annotation-free supervision.
