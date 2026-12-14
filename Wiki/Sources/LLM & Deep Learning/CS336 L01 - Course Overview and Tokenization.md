---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_01_overview_tokenization_claude]]"
authors: Percy Liang
venue: Stanford CS336 (LLM from Scratch), Spring 2026
date: 2026
tags: [course, tokenization, bpe, scaling, curriculum]
updated: 2026-08-03
---

## TL;DR

The opening lecture of CS336 sets the tone: LLMs are a **leaky abstraction** — if all you can do is prompt, you are locked into a design space defined by others, whereas fundamental research requires being able to tear up the whole stack. But frontier models have been industrialized ($10⁹-scale training, unpublished recipes), so this course explicitly teaches only **the two kinds of knowledge that transfer across scales**: mechanics and mindset, while intuitions are only presented with a warning. The master proposition of the whole course is `accuracy ≈ efficiency × resources` — the tokenization in the second half of the lecture is the projection of this proposition onto the first dimension.

## Key contributions / claims

- **A split into three kinds of knowledge**: mechanics (how to compute, how to shard) and mindset (profile first, estimate the FLOP ceiling first, run small-scale ablations first) transfer fully across scales; intuitions (which data mix / arch tweak improves scores) **do not necessarily transfer**, and can only be bought with millions of dollars' worth of experiments.
- **Two pieces of evidence that intuitions do not transfer**: the FLOP shares of attention/MLP are about 56%/44% in small models, but when scaled to 175B the MLP share shoots up to 80% — the optimizations you made for attention may be completely irrelevant at large scale; and emergence (Wei+ 2022) is a **phase transition**: not seeing something at small scale does not mean it does not exist at large scale.
- **The correct reading of The Bitter Lesson**: it is not "scale is all that matters" but "**algorithms that scale are what matter**". The two readings lead to completely opposite research agendas (giving up on research vs. specifically seeking algorithms that scale). Supporting data: ImageNet algorithmic efficiency improved **44×** over 2012–2019 (Hernandez+ 2020).
- **The tokenizer's contract and trilemma**: `(encode, decode)` must round-trip exactly; at the same time it should have a high compression ratio (attention is O(n²)), a small vocabulary (sparsity hurts learning), and support adaptive computation (1 token for common chunks, rare chunks split into several). The three pull against one another, and there is no absolute optimum.
- **The fatal flaw of each of the three naive schemes**: Character (vocab ≈ 150K and a poor compression ratio, losing on both ends); Byte (a clean vocab of 256, but compression ratio = 1, 16× the attention compute); Word (unbounded vocab, `<UNK>` distorts perplexity, and multilingual splitting rules cannot be written).
- **[[Byte Pair Encoding]] originated in data compression** (Gage 1994) rather than NLP, was introduced into NMT by Sennrich in 2015, and became standard with GPT-2's byte-level BPE. Training is "repeatedly merge the most frequent adjacent pair", and `num_merges` is the knob for compression ratio ↔ vocabulary size (32K → 200K); naive encode is O(merges × n), and the core exercise of A1 is to build an index for it.
- **Two non-negotiable conditions that "no tokenizer" must satisfy**: ① it must still operate on some kind of "chunk" (the information density of bytes/pixels/nucleotide bases is too low); ② the chunks must be variable-length (adaptive compute). So tokenizer-free schemes are essentially "**tokenization in disguise**", merely learning the tokenization inside the network (H-Net / BLT / MEGABYTE / ByT5 / TFREE).
- **Course structure and engineering mantras**: the five units Basics / Systems / Scaling / Data / Alignment correspond to the five assignments; most of the time spent training LLMs goes into managing the expressivity ↔ stability ↔ efficiency triangle; `C ≈ 6·N·D` is the most frequently used back-of-the-envelope formula in the whole course.

## Related

- Entities: [[Stanford University]] · [[OpenAI]] · [[LLaMA]] · [[GPT-2]] · [[EleutherAI]] · [[Qwen Team]] · [[Andrej Karpathy]] · [[tiktoken]]
- Concepts: [[Byte Pair Encoding]] · [[Transformer]] · [[Scaling Laws]] · [[Chinchilla Scaling]] · [[FLOPs]] · [[Large Language Model]] · [[Post-Training]] · [[GRPO]]
- [[Percy Liang]]
- [[The Bitter Lesson]]
- [[Tokenization]]
- [[Richard S. Sutton]]

## Related sources

- Next lecture: [[CS336 L02 - PyTorch and Resource Accounting]] (the baby step of the systems unit, breaking down and quantifying the right-hand side of `accuracy ≈ efficiency × resources`)
- [[CS336 L09 - Scaling Laws Basics]] (the expansion of this lecture's third unit: the full story behind D ≈ 20·N)
- [[CS336 L17 - Multimodal Models]] (later in the same course: the token concept extended from text to images / video)
- [[Lecture 09 - GPT Tokenizer]] (the prerequisite BPE video that Percy directly recommends in class)

> For details, see the original: `source_path`.
