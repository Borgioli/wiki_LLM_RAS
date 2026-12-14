---
type: entity
category: system
aliases:
  - Wan
  - Wan2.1
  - Wan 2.1
  - Wan2.2
  - Wan 2.2
  - Wan-14B
  - Wan2.1-I2V-14B
  - Wan tokenizer
  - Tongyi Wanxiang
domains:
  - Robotics
  - Surgery Robotics
  - LLM & Deep Learning
tags: [video-foundation-model, image-to-video, diffusion-transformer, tokenizer, open-weights, backbone]
updated: 2026-10-25
sources: 5
---

**Wan** is a family of open-source, large-scale video generation foundation models (image-to-video / text-to-video, [[Diffusion Transformer (DiT)]] backbone + video tokenizer). Its standing in this wiki is **the open-source base most often used as the backbone of robotics and surgical world models** - one of the two main supply lines, alongside NVIDIA's Cosmos series.

## Key facts

- **It is used as two different kinds of component, which must be kept apart**: (1) **the entire backbone** (further pretraining / post-training on top of it yields a domain video model); (2) **only its tokenizer** (the encoder-decoder for video latents, with the backbone chosen separately). [[VPP2]] belongs to the former (Wan2.1-I2V-14B), and [[SurgCast]] to the latter (**Cosmos-H DiT initialization + Wan tokenizer**).
- **"Same base" is therefore a usable attribution tool**: when two works share a Wan base, performance differences can be attributed fairly cleanly to what each of them added - both [[VPP2]] and LVP adapt Wan2.1-I2V-14B to the manipulation domain, so the gap between the two measures the shape of the training objective rather than the base.
- **Unadapted Wan barely follows instructions on robotics tasks**: in [[VPP2]] Table 2, the base Wan2.1-14B has an instruction-following success rate of 0.32 for human hands and **0.04** for robots. ==The use of this number is to delimit what exactly a "general video prior" does not contain==.
- Other occurrences within the vault: `Robotics/Papers/World Model/_SURVEY.md` records that DreamZero / Motus / GigaWorld-Policy and others likewise use Wan 2.x as their backbone.

## Related

- [[Latent Video Diffusion]]
- [[Diffusion Transformer (DiT)]]
- [[Flow Matching]]
- [[World Action Model (WAM)]]
- [[Cosmos-Policy]] · [[Cosmos 3 Edge]] - the other base supply line (NVIDIA Cosmos), often in the same comparison table as Wan
- [[VQ-VAE]] - the upstream idea behind video tokenizers

## Appears in

- [[VPP2]] - the base (Wan2.1-I2V-14B) and the weakest comparison item (0.04 for robots)
- [[SurgCast]] - uses only its tokenizer (that paper's DiT initialization is taken separately from the Cosmos-H line)
- [[CW-WAM]] - Wan2.2-TI2V-5B backbone (DreamZero-style joint video-action denoising, with no video decoding at inference)
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] - uses the Wan2.2-I2V-A14B high-noise expert as its backbone, with action coordinates directly reusing its 3D RoPE
- [[Surg-UniWorld]] - frozen Wan2.2-5B backbone + VACE-style side branch injecting edge / depth / optical flow control
