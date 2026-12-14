---
type: concept
aliases: [Vision Transformer, ViT]
domains: [LLM & Deep Learning]
tags: [multimodal, vision, tokenization, architecture, transformer]
updated: 2026-10-28
sources: 13
---
**Vision Transformer (ViT)** cuts an image into fixed-size patches, flattens them, linearly projects them to $d$ dimensions, adds positional encodings, and then feeds them into a standard [[Transformer]] (Dosovitskiy+ 2020, *An Image is Worth 16×16 Words*). In other words: **ViT is the tokenizer for images**.

## Why it matters

A [[Transformer]] only consumes tokens, while pixels themselves carry no semantics -- every non-text modality must first be converted into "semantic units". ViT provides this conversion, and the result is naturally a **sequence** rather than a feature map, so the entire LLM toolchain (long context, positional encoding, attention optimization, KV cache) can be reused directly for vision. In the CLIP paper, ResNet was the explicit control group; ViT won and became the default choice.

**Counterfactual**: without it, the vision side could only stop at CNN feature maps plus a specially designed cross-modal bridge, and the standard "vision encoder + linear projection + LM" template established by [[LLaVA]] would be out of the question -- because the thing being projected would not be a token sequence at all. A landmark result also shows the power of this route: zero-shot [[CLIP]] (ViT backbone) surpassed a ResNet-50 trained with supervision on 1.2 million labeled images.

**Reading the naming means reading the bill**: `ViT-L/14@336px` = Large / 14×14 pixels per patch / 336px training resolution → one image is cut into $(336/14)^2 = 576$ visual tokens. To obtain the whole-image vector, CLIP uses **attention pooling** (first take the global mean of all patch vectors as the query, then perform one attention against every patch) rather than a direct average -- letting the model selectively focus on semantically more important patches.


## Prerequisites

- [[Tokenization]] → [[Transformer]] → (this concept)

[[Tokenization]] is placed here deliberately: what ViT does is **tokenize images** -- cutting patches is defining the "atoms" of vision. For `ViT-L/14@336px`, one image is $(336/14)^2 = 576$ tokens, and this is the same kind of accounting as the compression ratio of BPE. Only if you see it as "the vision version of tokenization" rather than "replacing CNNs with Transformers" do the later token explosion of AnyRes and the motivation for [[Token Pruning]] follow naturally.

## Variants / Lineage

- **ViT (2020) → CLIP's ViT-L/14** -- the default backbone for contrastive image-text pretraining; five years after release, it (and the SigLIP variants) remains the mainstream for semantic image understanding.
- **OpenCLIP ViT-bigG** -- the open-source reproduction line, used by the LLaVA series.
- **Qwen2-VL's 675M ViT** (DFN pretraining) + truly dynamic resolution: the image is cut into 224×224 **tiles**, each tile is encoded with ViT/14, and then 2×2 patch features are merged into one token → 66 tokens per tile. A high-definition document can reach 11000 tokens, while a simple equation image needs only 8. See [[Qwen-VL]].
- **AnyRes**: a high-resolution image is cut into non-overlapping tiles that are encoded separately and then concatenated, resolving the conflict between "fixed resolution ↔ OCR accuracy" ("J would look like I, and then it's game over"); the cost is token explosion, which requires modality balancing (≤9 tiles for a single image, reduced resolution for multiple images, and even lower per video frame with at most 32 frames).
- **Qwen3-VL switches to SigLIP-2**, and uses DeepStack to inject the outputs of the various vision layers into the residual stream of the corresponding LM layers, rather than injecting only into the first layer.

## vs.

- **vs. [[Convolutional Neural Network]]**: CNNs come with translation invariance, locality, and multi-scale inductive biases; ViT has almost no priors and relies on data and scale to buy performance. But the real reason it won in the LLM era is not accuracy but the **interface** -- its output is a token sequence that can be concatenated directly into a language model's context.
- **vs. [[VQ-VAE]] discrete tokenizer**: ViT produces **continuous** vectors (strong understanding, but cannot generate directly); VQ-VAE quantizes a 512×512 image into 1024 **discrete** tokens (codebook 8192), truly sharing the token space with text and allowing standard autoregressive generation. The cost is that discretization inevitably loses information, argmin is non-differentiable and requires a straight-through estimator, and mixed training on low-entropy text and high-entropy images causes norm growth and logit drift, which must be stabilized with QK Norm + z-loss (Chameleon's bill).
- **vs. tile**: the 224×224 tile of Qwen2-VL is the **outer** split (it determines how many segments are sent into the encoder), while the ViT/14 patch is the **inner** split (it determines the token granularity inside the encoder). The two are often conflated, which puts token counts off by an order of magnitude.

## Related

- [[Transformer]] · [[CLIP]] · [[LLaVA]] · [[Qwen-VL]]
- [[Contrastive Learning]] -- the most important pretraining objective for ViT
- [[VQ-VAE]] -- the other route: discretization
- [[Convolutional Neural Network]] · [[Representation Learning]] · [[Tokenization]]
- [[RoPE (Rotary Position Embedding)]] -- MRoPE extends it to the three axes of time/width/height
- [[DINO-WM]]
- [[LeJEPA]]
- [[Segment Anything (SAM)]]
- [[Self-Supervised Learning]]
- [[Token Pruning]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[CS336 L17 - Multimodal Models]]
- [[H-JEPA (Hierarchical JEPA)]] -- the skeleton of every level of the hierarchy: level 1 in the simulated environments is ViT-Tiny (taking the [CLS] token), and DROID switches to **ViT-S/16**; the upper-level encoder degenerates into a two-layer MLP, and the predictor is a causal transformer.
- [[RoboJEPA (Scaling Robotic Latent World Models)]] -- the predictor itself is a ViT (22M→8B), but several changes made for scaling are worth noting: **RMSNorm** replaces LayerNorm, ==**QK-normalization is singled out as the key to training stability when scaling up data and model**==, **4D RoPE** ($t,i,j,v$, making "view" its own separate position axis) + a per-layer per-view bias after RoPE (so the view order can be randomized), GQA, head dim 64→128.
- [[HWM (Hierarchical Planning with Latent World Models)]] -- the low level of the Push-T branch is a 25M-parameter **causal ViT** (on top of a frozen DINOv2), and the high level scales up to 75M; the Franka action encoder is a transformer that uses a **CLS token** to project into the macro-action space. ⚠️ Contrast: the maze branch is **convolutional** throughout (PLDM), showing that the hierarchy idea is not tied to ViT.
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] -- the backbone for surgical instrument pose correction: two sets of stereo masks, real + rendered, are stacked into a ViT, fused with keypoint / edge-line MLP features, and output a 10-dimensional correction; the training signal comes from differentiable rendering rather than annotation
- [[InnerLogic-Surg]] -- a family of ViT-S/B/L encoders for the surgical domain

## Next

- [[CLIP]] -- the most important use of ViT: giving it a training objective whose **semantics are defined by text**.
- [[Vision-Language Model (VLM)]] -- the premise on which the "vision encoder + linear projection + LM" template holds is precisely that ViT's output is naturally a sequence rather than a feature map.
- [[Token Pruning]] -- how to cut down the bill of 576 visual tokens.
