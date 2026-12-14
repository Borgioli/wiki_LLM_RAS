---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_17_multimodality_claude]]"
authors: 
venue: Stanford CS336 (LLM from Scratch), Spring 2026
date: 2026
tags: [course, multimodal, vlm, clip, vq-vae]
updated: 2026-08-03
---

## TL;DR

One main thread runs through the whole lecture: **a [[Transformer]] only consumes tokens, so every non-text modality must first be turned into tokens** -- and pixels carry no semantics on their own, so a token must be a "semantic unit". Following this thread through CLIP → SigLIP → LLaVA → three generations of Qwen-VL → Chameleon, the fork we arrive at is: either encode images into **continuous** vectors injected into the LM (strong understanding, no generation), or encode them into **discrete** tokens in a space shared with text (can generate, aesthetically unified, but discretization inevitably loses information and training is unstable). The lecturer's judgment is that frontier omni models will most likely take the continuous encoder + diffusion generation route rather than the purely discrete one (explicitly marked as speculation).

## Key contributions / claims

- **CLIP's objective function is essentially 2n n-way classifications**: an n×n similarity matrix within the batch, with the diagonal as positive samples, and bidirectional cross-entropy for image→text and text→image. The cost is that **the loss function is strongly coupled to batch size** -- the negatives are the other samples in the same batch, so a huge batch of about 32K is needed. The data is 500K query words × 20K pairs ≈ **400 million** (image, text) pairs, not released (OpenCLIP + LAION-5B is the open-source reproduction).
- **ViT is the tokenizer for images**: patch splitting → flatten → linear projection → positional encoding. `ViT-L/14@336px` decodes as Large / 14×14 pixel patches / 336px training resolution, so one image = $(336/14)^2 = 576$ visual tokens. CLIP obtains the whole-image vector with attention pooling (using the global mean as the query and then applying attention) rather than directly taking the average. The landmark result: **zero-shot CLIP outperforms a ResNet-50 trained with supervision on 1.2M labeled images**.
- **SigLIP replaces softmax with pairwise sigmoid binary classification**, decoupling the loss from batch size (n×n multi-class classification → n² independent binary classifications). This has two consequences: it is clearly better than CLIP at small batch sizes (< 16K) (CLIP's loss degrades, while SigLIP merely has higher variance); and the loss is fully parallelizable, with no need for a cross-device global softmax -- CLIP trained for 10 days on 256 TPU v3s, whereas SigLIP trained for **5 days on 32 TPU v4s**.
- **LLaVA established the standard template for VLMs**: CLIP vision encoder + linear projection $W$ + Vicuna, with two-stage training (Stage 1 freezes both ends and trains only $W$ for alignment; Stage 2 trains $W$ + LM for instruction tuning). The data consists of 158K conversation / detailed description / complex reasoning samples synthesized by feeding MS COCO's human-written captions / bboxes to GPT-4. The whole process is closer to mid/post-training "stitching" than to pretraining from scratch.
- **AnyRes resolves the tension between fixed resolution and OCR accuracy**: a high-resolution image is cut into non-overlapping tiles that are encoded separately and then concatenated ("if a J looks like an I, you're done for"). The cost is an explosion in token count, so modality balancing is needed -- LLaVA OneVision lets single images use full AnyRes (≤9 tiles), drops multi-image inputs to the base resolution, and gives each video frame an even lower resolution with at most 32 frames, the goal being comparable token budgets for the three kinds of modality.
- **Cross-modal transfer was a surprising finding**: training only on single-image chart / OCR / visual prompting data, generalization emerged in multi-image scenarios, GUI agent tasks, and video visual prompting.
- **The evolution axes across the three generations of [[Qwen-VL]] are clear**: v1 used one cross-attention layer to compress the image to a **fixed length of 256** (the lecturer predicted on the spot that "this will definitely get changed"); v2 switched to a 675M ViT + truly dynamic resolution (each 224×224 tile → 66 tokens, a high-resolution document can reach 11000 tokens, a simple equation image only 8) and proposed **MRoPE** (the positional encoding is split into three axes, time/width/height, each with its own RoPE, then concatenated); v3 switched to SigLIP-2, a 256K context, **interleaved MRoPE** (Qwen2 gave each of t/w/h a contiguous frequency band, so the time axis had only low frequencies and the height axis only high frequencies; with interleaved allocation, all three axes get the full band), explicit video timestamp tokens, and a per-token loss normalized by $\sqrt{\text{seq len}}$, while the adapter uses DeepStack to inject the outputs of the various vision layers into the residual streams of the corresponding LM layers rather than only into the first layer.
- **Chameleon's discrete route and its bill**: [[VQ-VAE]] quantizes a 512×512 image into **1024 discrete tokens** (codebook size 8192), so image and text truly share a token space, and the model can be trained in the standard autoregressive way and can also generate images. But argmin is non-differentiable and requires a straight-through estimator; worse still, **mixed training on low-entropy text + high-entropy images** causes norm growth and logit drift, which must be stabilized with **QK Norm + z-loss**. Overall performance is still weaker than the VLM + diffusion approach, with OCR suffering especially.
- **Three open questions to close**: understanding and generation place asymmetric demands on the encoder (semantics vs pixel-level detail); the information density of video is far lower than that of text, so video tokens must not be allowed to drown out text; long context is the real bottleneck for multimodality. Another piece of corroborating evidence: 5 years after CLIP's release, contrastive image-text pretraining (or its SigLIP variant) is still the mainstream approach to semantic image understanding.

## Involves

- Entities: [[OpenAI]] · [[Meta AI]] · [[Qwen Team]] · [[Qwen-VL]] · [[Google DeepMind]] · [[Stanford University]] · [[GPT-2]]
- Concepts: [[Transformer]] · [[Contrastive Learning]] · [[VQ-VAE]] · [[Foundation Model]] · [[Text-to-Image Generation]] · [[Convolutional Neural Network]] · [[Representation Learning]]
- [[CLIP]]
- [[LLaVA]]
- [[RoPE (Rotary Position Embedding)]]
- [[Vision Transformer (ViT)]]
- [[Vision-Language Model (VLM)]]

## Related sources

- Previous lecture: [[CS336 L16 - RLVR and GRPO]] (this lecture extends the text-only post-training framework to multimodality)
- [[CS25 L09 - Natively Multimodal Intelligence]] (the CS25 perspective on the same topic)
- [[CS336 L01 - Course Overview and Tokenization]] (the text version of "what is a token"; this lecture replays the same question on images / video)
- [[CS25 L03 - SSM Trade-offs]] (likewise argues that "data must be at the right level of abstraction", only approached from architecture rather than modality)

> For details, see the original: `source_path`.
