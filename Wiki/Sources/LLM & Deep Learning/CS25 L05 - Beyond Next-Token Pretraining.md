---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_05_next_token_next_gen_claude]]"
authors: Shrimai Prabhumoye
venue: Stanford CS25 (Transformers United) V6
date:
tags: [course, pretraining, reasoning, rl, data-curriculum]
updated: 2026-08-03
---

## TL;DR

The main thread is an economic argument: Epoch AI predicts that around 2030 LLMs will have consumed more than 95% of human-produced data, so the next generation of capability gains **can no longer be bought by adding data**, and can only come from changing "how much the model learns from each token". Using four "students who have the same textbooks but study differently", Pascal / Volta / Ampere / Hopper, as a unifying framework, the speaker presents a three-level progression of changes to the pretraining algorithm: data curriculum → moving reasoning earlier → turning RL into the pretraining objective (RLP). The counterintuitive core of the whole lecture is that **reasoning should not be a module bolted on only at post-training**: the advantage gained by laying its foundation during pretraining cannot be made up afterwards.

## Key contributions / claims

- **Two-phase pretraining (curriculum)**: first "diversity first" (large amounts of medium- and low-quality web pages + high-quality sources at low epochs), then "quality first" (math/Wikipedia/code repeated for many epochs). This averages +17% over sampling from the natural distribution; "optimal mixture but random order" alone is worth only 3.4%, which shows that **the ordering itself makes an independent contribution**. Reversing the order (refined first, broad later) is actually worse.
- **Pipeline for constructing the data mixture**: quality estimation ([[FineWeb-EDU]]-style classifiers scoring educational value from 1 to 5, Essential Web fine-grained labels) + epoch estimation (fix a base mixture, gradually add repetitions while removing an equal amount of low-quality web pages, and find the point where the marginal gain vanishes, doing this per domain rather than per individual dataset).
- **Four experimental lessons on moving reasoning earlier**: adding reasoning data already at pretraining → +16% after pretraining; still +9.3% after SFT; **high-quality data carries a "hidden gain"** (LMQ vs LDQ show almost no difference after pretraining, but pull 4.25% apart after SFT); giving the No-Reason base 2× epochs of SFT still does not let it catch up (3% behind), and with a fixed reasoning-data budget, "putting part of it into pretraining" is 12% better than "putting all of it into SFT".
- **After the full pipeline, the gap is not washed out but actually widens**: Ampere vs Volta, after going through pre-training + SFT + [[RLHF]], averages +19%, and +39% on hard math such as AIME.
- **RLP = replacing the binary reward of [[GRPO]] with an information-gain reward**: $R=\log P_\theta(x_{t}\mid c,\text{thought}) - \log P_\phi(x_t\mid c)$, i.e., the log-probability gain of "think first, then predict" over "predict directly". Properties: **dense** (can be applied at any token in a document and takes continuous values, in contrast to [[Reinforcement Learning from Verifiable Rewards]], which gives 0/1 only at the end of a sequence), **verifier-free**, and the reward is negative when the thinking is useless. The No-Think baseline uses a lagged EMA copy, balancing "keeping up" with "preventing reward hacking".
- **The data efficiency of RLP is a hard result**: on Qwen 3 1.7B, running RLP on 1B of general corpus (not reasoning-specific) gives +19% over the original base and +17% over standard CPT with an equal number of tokens; **flop-matched, RLP with 170M tokens beats CPT that has seen 6B tokens (35×) by 14%**; NeMoTron Nano 12B V2 (Mamba2 hybrid), with 250M tokens of RLP added on the 19.8T checkpoint, is 35% higher than the complete checkpoint trained to the full 20T — it holds across both scales and architectures.
- **Differences from concurrent work**: Quiet-STaR / RPT / RLPT rely on an external verifier and sparse binary rewards, and RPT also first uses an external filter to pick "tokens suitable for scoring"; RLP has no external selection process at all (in the experiments the tokens are simply chosen at random), and is 4% higher than RPT under the same OmniMath setting.
- **The speaker's assessment of the current state of [[RLHF]]**: it has receded from being dominant to being a smaller part of the [[Post-Training]] pipeline, mixed into the RLVR pipeline; reward hacking and bias are ongoing work in alignment, and RLAIF is a possible direction.

## Involves

- Entities: [[NVIDIA]] · [[Qwen Team]] · [[Stanford University]] · [[FineWeb-EDU]]
- Concepts: [[Large Language Model]] · [[Scaling Laws]] · [[GRPO]] · [[RLHF]] · [[Reinforcement Learning from Verifiable Rewards]] · [[Supervised Fine-Tuning]] · [[Post-Training]] · [[Chain-of-Thought]] · [[Reinforcement Learning]]

## Related sources

- [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]] (the previous lecture in the same series: scaling on the compute side, while this lecture covers the data/algorithm side)
- [[Lecture 08 - GPT Training Pipeline and RLHF]] (Karpathy's four-stage pipeline — this lecture is precisely questioning the idea that "reasoning appears only in the last two stages")
- [[CS336 L09 - Scaling Laws Basics]] (the scaling-side basis for the proposition that "data will run out")

> For details, see the original: `source_path`.
