---
type: concept
aliases: [The Bitter Lesson]
domains: [LLM & Deep Learning]
tags: [concept, research-methodology, scaling, philosophy-of-ai]
updated: 2026-08-03
sources: 1
---
**The Bitter Lesson** is Rich Sutton's famous essay: in the history of AI, methods relying on hand-engineered domain knowledge have repeatedly been beaten by "general methods that can absorb more compute and data". But Percy Liang issued a specific warning in the very first lecture of CS336: **this essay has been over-cited to death in ML circles, and most people have understood it wrong**.

## Why it matters

The crux is that the two readings differ by only a few words, yet lead to completely opposite research directions:

> ❌ Wrong reading: *scale is all that matters, algorithms don't matter.*
> ✅ Correct reading: **algorithms that scale are what matter.**

**What happens without this distinction**: the wrong reading ends at "then I'll just coast and stop studying algorithms" -- abandoning research; the correct reading ends at "I will deliberately look for the algorithms that keep improving after being scaled up" -- still research, only with scalability as the new selection criterion. The very existence of CS336 as a whole (teaching you to tear up the whole stack, rather than only teaching prompting) rests on the latter reading.

## Down to the formula

Percy condenses this idea into one plain equation, which is the parent proposition of the entire course:

```
accuracy  ≈  efficiency  ×  resources
                 ↑             ↑
           output / input    input
```

It looks like a truism, but what it actually means is: **with resources fixed, all controllable variables are concentrated in the single term efficiency**, so there is only one research goal -- raising efficiency. And efficiency carries completely different weight at different scales: in a small experiment, being 2x slower just means waiting a few more hours, while in a \$100M training run a 5% efficiency gain is \$5M plus the strategic value of the time window. **Efficiency is not a nice-to-have; it is a matter of life and death**. Empirical support: Hernandez+ 2020 measured a **44×** improvement in **algorithmic efficiency** on ImageNet over 2012-2019 (the FLOPs needed to reach the same accuracy dropped to 1/44, not counting hardware improvements) -- this is the most direct counterevidence to the "algorithms don't matter" reading.

## vs.

- **vs. [[Scaling Laws]]**: The Bitter Lesson is a **qualitative research methodology** (what kind of algorithm to look for), while a scaling law is a **quantitative prediction tool** (what this curve gives when extrapolated to 1e25 FLOPs). The latter happens to be usable for testing the former: the empirical regularity from CS336 L09 is that "the slope almost never changes, and interventions only shift the intercept", so the thing to worry about with a new trick is not whether it can improve the score, but **whether it can change the slope** -- and changing the slope is extremely rare. This is the actionable version of the Bitter Lesson.
- **vs. the popular "compute is king" version**: The popular version simply erases the efficiency term, which amounts to claiming `accuracy ≈ resources`. The 44× gain in algorithmic efficiency means this assertion does not even hold up against the data.
- **vs. domain knowledge (inductive bias)**: What Sutton opposes is **hard-coding** domain knowledge **into the method**, not understanding the domain. [[Tokenization]] is a living specimen: BPE is still around precisely because the pure byte approach has a compression ratio of 1 and 16× the attention computation; and the so-called tokenizer-free approaches are essentially "covert tokenization", learning the segmentation inside the network -- the handcrafted rules leave the stage, but the problem itself does not.

## Related

- [[Scaling Laws]] · [[Chinchilla Scaling]] -- the quantitative interface to "algorithms that scale"
- [[FLOPs]] -- the unit in which efficiency is priced; `C ≈ 6ND` is the most frequently used back-of-the-envelope formula in the whole course
- [[Percy Liang]] -- the source of the correct reading in this note; [[Tokenization]] -- a concrete battleground of hand-designed vs. learned
- [[Large Language Model]]
- [[Richard S. Sutton]]

## Appears in

- [[CS336 L01 - Course Overview and Tokenization]]
