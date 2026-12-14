---
type: entity
category: dataset
aliases: [Common Crawl, CommonCrawl, Public Crawl Corpus]
domains: [LLM & Deep Learning]
tags: [entity, dataset, pretraining-data, web-crawl, data-pipeline]
updated: 2026-08-03
sources: 2
---
**Common Crawl** is a non-profit organization founded in 2007 that crawls the whole web once a month and publicly releases the dumps -- it is the only open web corpus available to the vast majority of teams without their own crawler, and it is the raw-material base of almost every open-source pre-training dataset from the [[GPT-2]] era to the present.

## Key Facts

- **Scale**: one crawl per month, each adding 3-5 billion pages; the official website reports a cumulative 300 billion pages -- Percy Liang questioned this figure on the spot ("multiplying the per-crawl number by about 20 does not get you to 300 billion"). The single-crawl sample given on the slide: **the April 2026 crawl has 2.19 billion pages and 372.2 TB**, and contains essentially no images.
- **Crawling = graph traversal**: using Apache Nutch, starting from hundreds of millions of seed URLs, pop -> download -> extract hyperlinks and enqueue them. Three types of policy determine the behavior: selection (which pages to download), politeness (obey robots.txt, do not overwhelm servers), and re-visit (how often to return).
- **Duplication is structural**: the same URL may return different content depending on state, and different URLs often point to nearly identical content (mirror sites are an explicit source) -- this is the root reason why every downstream dataset must do [[Data Deduplication]].
- **WARC vs WET**: WARC is the raw HTTP response (i.e., HTML), while WET is the plain text converted by Common Crawl itself, and **the conversion is lossy**. DCLM's ablation shows that text produced by Trafilatura / Resiliparse is clearly better than the official WET (CS336 L14 further notes that Resiliparse slightly beats Trafilatura) -- a trivial engineering choice such as "how to convert HTML into text" propagates all the way to downstream model accuracy.
- **It is not complete**: the C4 paper used 12 dumps to reproduce WebText-style filtering and obtained only 17 GB of text, whereas the original WebText had 40 GB -- indicating gaps in Common Crawl's coverage. Walled gardens (Facebook / X / paywalls), the deep web, and Cloudflare anti-crawling each cut off a chunk.
- **The raw pool is enormous, the usable fraction tiny**: DCLM processed Common Crawl directly to obtain the completely unfiltered **DCLM-pool, 240 trillion tokens**; DCLM's fastText classifier ultimately kept only **1.4% (3.8T tokens)**. The whole story of [[Data Filtering]] lies in this gap.
- **PDFs are often truncated in the dumps** (the files are too large); to get complete PDFs you must recrawl.
- **The hazard of cross-dataset deduplication**: Common Crawl already contains Wikipedia, so explicitly concatenating the two for training causes a silent leak, and is also a common entry point for [[Benchmark Contamination]].
- **CCNet's demonstration**: by scoring Common Crawl with a KenLM trained on Wikipedia, it showed that "filtered Common Crawl" can beat pure Wikipedia -- a victory of data quantity. [[LLaMA]] later redefined the positive examples as "pages *cited* by Wikipedia".

## Related

- [[Data Filtering]] -- the process that takes you from 240T down to a single-digit percentage
- [[Data Deduplication]] -- a necessary step forced by the inherent repetitiveness of crawling
- [[Data Mixing]] -- Common Crawl is usually the largest and also the lowest-quality stream in the mixture
- [[FineWeb-EDU]] · [[LLaMA]] · [[GPT-2]] -- all use it as raw material
- [[Fair Use]] -- "can be crawled" and "can be used" are two different questions
- [[Percy Liang]] · [[Large Language Model]]

## Appears in

- [[CS336 L13 - Data Sources and Copyright]]
- [[CS336 L14 - Data Filtering, Deduplication, and Mixing]]
