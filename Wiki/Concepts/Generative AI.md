---
type: concept
aliases: [Generative AI, Generative Artificial Intelligence, GenAI]
domains: [LLM & Deep Learning, Podcasts]
tags: [concept, generative-ai, philosophy]
updated: 2026-08-03
sources: 5
---
**Generative AI** is the collective term for AI systems that can generate new content (text, images, music, etc.). It encompasses [[Large Language Model]], diffusion models, and [[Text-to-Image Generation]], as distinct from discriminative models that only perform classification/prediction.

## Why It Matters
- It is the technical premise for the discussion in Overthink Ep080 of "can AI create art": the history of algorithmic art, from Harold Cohen/AARON to Obvious/Christie's, converges here.
- It raises philosophical controversies such as [[AI Creativity]], authorship, and the lack of [[Embodiment]].
- It is closely intertwined with social issues such as [[AI Ethics]], copyright, and labor displacement.

## vs.

- **vs. discriminative models**: generative approaches model $p(x)$ or $p(x\mid c)$, whereas discriminative ones only model $p(y\mid x)$. The dividing line is not "whether the output is long" but **whether the entire data distribution needs to be covered** -- this is also the structural reason why generative models are inherently more expensive and more prone to [[Hallucination|hallucination]]: they must give answers even for regions they have never seen.
- **vs. [[Large Language Model]]**: an LLM is one instance of this page's concept in the text modality, not a synonym for it. Using the terms interchangeably misses the diffusion model branch -- and that branch's training objective, sampling method, and failure modes are all completely different from those of autoregression.
- **vs. [[AI Creativity]]**: **this page is about technical capability, that page is about evaluative judgment.** Generating new content is a verifiable fact; "whether it counts as creation" is not. This vault separates the two precisely to prevent technical progress from being automatically cashed in as philosophical conclusions.

## Related
- [[Large Language Model]]
- [[Text-to-Image Generation]]
- [[AI Creativity]]
- [[Embodiment]]

## Appears in
- [[Overthink Ep080 - Art and AI]]
- [[Overthink Ep153 - Cuteness]]
- [[Overthink Ep164 - Haraway Cyborg Manifesto]]
- [[Overthink Ep165 - Pornography]]
