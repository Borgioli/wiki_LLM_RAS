---
type: concept
aliases: [Fair Use, Copyright Fair Use]
domains: [LLM & Deep Learning]
tags: [copyright, data, law, pretraining-data, policy]
updated: 2026-08-03
sources: 1
---
**Fair Use** is a defense provided by Section 107 of the US Copyright Act: copyrighted works may be used even without a license. Whether it applies is judged by **four factors** — and Percy Liang stresses that these are not hard rules, only **tendencies**, which a judge must weigh if the matter goes to court.

## Why It Matters

The premise is that sobering one-line summary: "**basically everything on the Internet are copyrighted**". The 1976 Copyright Act relaxed the threshold from published to **fixed**, so protection is automatic without registration (registration, $65, is needed only to sue). Pretraining corpora therefore almost inevitably contain copyrighted works, and **the very first step of copying the data** may already constitute infringement — "copy" is right there in the word "copyright".

**Counterfactual**: without the fair use route, licensing would be the only path left for legal training. Common Pile (8 TB, entirely permissively licensed) shows that this path is "not bad but cannot beat Qwen", and it also has to deal with **license laundering** (casually slapping CC-BY on copyrighted works) and the fact that **a collection's license does not carry over to the individual works** (Dolma being labeled ODC-By does not mean every item in it is free); it must also give up all synthetic data — the generative models themselves were most likely trained on unlicensed data, so using their output amounts to something close to data laundering. The entire open pretraining ecosystem would collapse back to a corpus an order of magnitude smaller.


## Prerequisites

- [[Data Deduplication]] → (this concept)

The prerequisite points to a **technical fact** rather than legal history: copyright risk takes the concrete form of **verbatim reproduction**, and the probability of reproduction is strongly correlated with how many times the content appears in the training set. Deduplication is therefore both an efficiency measure and a legal mitigation measure — without understanding this causal link, this page is just a list of external constraints.

## The Four Factors

| # | Factor | Tendency |
|---|---|---|
| 1 | Purpose and character of the use | Educational favored over commercial; **transformative** favored over reproductive |
| 2 | Nature of the work used | factual favored over fictional (a page of World War II facts receives less protection than a highly creative poem) |
| 3 | How much of the original was used / how central that portion is | snippet favored over the entire work |
| 4 | Effect on the market for the original | Providing a substitute or reducing the original author's ability to monetize weighs against |

Two implications for language models: training is **intuitively** transformative in nature (the goal is to extract general ideas rather than the particular expression), but this is not an established fact; at the same time, whatever the copyright position, language models do affect the market for writers and artists — which corresponds precisely to factor 4.

## Lineage of Case Law

- **Authors Guild v. Google** (filed 2005, district court found fair use in 2013, affirmed by the Second Circuit in 2015): Google Books indexed works and displayed snippets, setting a precedent for the question "is training fair use?".
- **Bartz et al. v. [[Anthropic]]** (filed 2024, summary judgment 2025): training is fair use; but **pirated copies are not fair use — even if you never train on them**; buying books, tearing off the bindings, and scanning and digitizing them for one's own use is **also** fair use; however, purchasing cannot absolve the "original sin" of earlier piracy → **$1.5B settlement**, roughly $3,000 per book.
- **Kadrey et al. v. [[Meta AI]]** (filed 2023, summary judgment 2025): on the record of this case, training is fair use; the torrenting / distribution part is still pending. What gave the plaintiffs their handle on Meta was that the [[LLaMA]] paper itself disclosed Books3 — which is why nobody talks about their own data anymore. **NYT v. [[OpenAI]] / Microsoft** (2023, the evidence being that near-verbatim articles could be prompted out) is still in pretrial / discovery.
- The rulings are all very **narrow**: they do not say that "training on any copyrighted content" is fair use, only that it was acceptable in these specific cases.

## vs.

- **vs. License**: a license falls under contract law, is "a promise not to sue", and is obtained **in advance**; fair use is an **after-the-fact** defense that does not require the other party's consent but does require weighing by a judge. Creative Commons is a family rather than a single license — CC0 is the closest to the public domain, while variants with NC (non-commercial) / ND (no derivatives) may not be suitable for commercial training.
- **vs. ToS**: even if you have a license or can invoke fair use, **the ToS may still impose additional restrictions** — many videos on YouTube are CC-licensed, but its ToS forbids scraping with bots. license / fair use / ToS are three layers, each of which can independently block you.
- **vs. verbatim memorization**: ML circles often equate the copyright question with "has the model memorized the training data", but copyright protects **expression**, and also protects plots and characters (the character "Harry Potter" can be copyrighted), while parody is in fact more likely to be fair use. Percy's summary: **"copyright is about semantics and economics. It's definitely not about n-gram overlap."**
- **vs. public domain**: once the term expires, a work enters the public domain and anyone may use it freely (the lecture simplifies this to "75 years"; the actual rules are more complex, such as the author's life + 70 years / 95 years after publication). In addition, a collection as such is not copyrightable, and copyright protects only expression, not ideas — reimplementing an algorithm is fair use, while copying its code is not.

## Related

- [[Common Crawl]] —— the body of data where the fair use dispute becomes concrete
- [[Data Filtering]] · [[Synthetic Data]] —— why the permissive-only route gives up the latter
- [[Anthropic]] · [[Meta AI]] · [[OpenAI]] · [[LLaMA]] · [[Large Language Model]]

## Appears in

- [[CS336 L13 - Data Sources and Copyright]]

## Next

- [[Data Deduplication]] —— the technical side of the same coin.
- [[AI Ethics]] —— the broader framework: copyright is only one branch of the disputes over data use.
- [[Scaling Laws]] —— where the tension lies: data demand grows with scale, but the legally obtainable portion does not.
