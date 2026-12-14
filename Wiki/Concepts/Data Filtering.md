---
type: concept
aliases: [Data Filtering, Quality Filtering]
domains: [LLM & Deep Learning]
tags: [concept, data, pretraining-data, quality-classifier, corpus]
updated: 2026-09-29
sources: 1
---
**Data filtering** means picking out, from a raw web crawl, the subset that "looks like good data". The abstract form is always the same: given a **target sample T** (what you have decided is the good stuff) and **raw material R** ([[Common Crawl]]), find the part of R that resembles T. The only differences are what T is, what "resembles" means, and which scoring function is used.

## Why it matters

Percy calls it "**one of the most important things**" in data processing, and the reason is scale: the unfiltered DCLM-pool has **240 trillion tokens**, while what actually gets trained on is under 3 trillion — "How do you go from 200 trillion to less than 3 trillion? That is obviously a huge reduction, and it deserves a lot of attention."

**What happens without it**: this is not hypothetical, it was the common experience of 2019–2020 — **any attempt to train directly on Common Crawl produced garbage**. The worldview at the time was "you have some small, high-quality datasets, plus this mess that is Common Crawl", and C4, CCNet and GPT-3 were different answers to "how to fish out a larger but still high-quality subset from it". The cost on the other side is just as real: filtering too aggressively exhausts the token budget — Nemotron-CC was aimed squarely at the fact that "DCLM cuts away about 90% of the data". **There is a sweet spot in between**.

A related and often overlooked entry-point effect: Common Crawl releases both WARC (raw HTML) and WET (lossy text conversion), and DCLM's ablation shows that **text converted by Trafilatura / Resiliparse is better than using WET directly** — even how the HTML→text conversion is done propagates to downstream accuracy.

## Variants / lineage: rule-based vs. classifier-based

| Year | Dataset | Quality signal | School |
|---|---|---|---|
| 2019 | [[GPT-2]] WebText | Outbound links with Reddit karma > 3 as a quality proxy | Precursor to classifiers (heuristic proxy) |
| 2019 | CCNet | A **KenLM 5-gram** trained on Wikipedia assigns each document a probability score | Model scoring |
| 2019 | C4 | Hand-written rules: keep terminal punctuation, remove pages containing `{` (**which wiped out code along the way**), langdetect p(en)>0.99 | Rules |
| 2020 | GPT-3 | Classifier distinguishing {WebText, Wikipedia, Books} from the rest | Classifier |
| 2021 | Gopher / MassiveText | Hand-written rules (e.g. "80% of words contain at least one alphabetic character") + SafeSearch for toxicity | Rules |
| 2022– | RefinedWeb / FineWeb / Dolma | Gopher + C4 rules, **deliberately avoiding model-based filtering so as not to inject bias** | Rules |
| 2024 | **DCLM** | fastText linear classifier: positives = OpenHermes-2.5 (GPT-4-generated instruction data) + ELI5, negatives = RefinedWeb; selects **1.4% (3.8T tokens)** out of 240T | Classifiers become the norm |
| 2024 | Nemotron-CC | Classifier ensemble (distilling Nemotron-340B's educational-value scores into fastText) + **large-scale synthetic rewriting** → 6.3T | Classifiers + [[Synthetic Data]] |

Two threads are worth noting separately: (1) [[LLaMA]] changed the criterion from "whether it links out to Wikipedia" to "**whether it is cited by Wikipedia**", because Wikipedia itself is too formulaic; (2) DCLM uses "GPT-4-generated instruction data" as its definition of high quality, and Percy's comment was that this is "a bit weird, but *somehow it works*" — the essence of a quality classifier is that **quality is defined by what counts as a positive example**; there is no universal "quality".

## vs.

- **vs. [[Data Deduplication]]**: both shrink the dataset, but along different axes — deduplication removes **redundancy** (the same content appearing multiple times), filtering removes **low quality**. After deduplication the data may still be full of garbage, and after filtering it may still be repetitive. ⚠️ Token counts reported in papers often include repetition over multiple epochs, and the number of unique tokens is frequently far smaller than the reported value (Llama 3 reports 15T, Qwen 3 reports 36T), which directly affects data budget judgments made using [[Chinchilla Scaling]].
- **vs. [[Data Mixing]]**: filtering determines **membership** (whether this document gets in), mixing determines **proportions** (how much each source accounts for). The former is a per-document binary decision, the latter a global allocation of ratios.
- **vs. selecting data sources**: for the three high-quality veins (Wikipedia / GitHub / arXiv), you should **download dumps rather than crawl** — but "high quality" does not mean they can be trusted blindly: Carlini+ 2023 pointed out that Wikipedia's regular dump schedule is itself an attack surface, and reverting a malicious edit after it was injected before a dump does not help.

## Related

- [[Common Crawl]] · [[Data Deduplication]] · [[Data Mixing]] — the other three steps of the data pipeline
- [[Synthetic Data]] — Nemotron-CC uses rewriting to recover "what filtering threw away"
- [[FineWeb-EDU]] · [[GPT-2]] · [[LLaMA]] — representatives from the lineage table
- [[Fair Use]] — the other half of the constraints, determining which raw material **may** enter R
- [[Chinchilla Scaling]] · [[Model Distillation]] · [[Percy Liang]]
- [[Demonstration Data Curation]] — the projection of the same thing onto robot demonstration data: the unit is a frame/episode rather than a document, and the criterion is "whether anything is being done"

## Appears in

- [[CS336 L13 - Data Sources and Copyright]]
