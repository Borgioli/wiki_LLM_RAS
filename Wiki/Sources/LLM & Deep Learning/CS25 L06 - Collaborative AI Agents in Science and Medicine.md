---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_06_science_medicine_agents_claude]]"
authors: Vivek Natarajan
venue: Stanford CS25 (Transformers United) V6
date: 
tags: [course, multi-agent, ai-for-science, medicine, agent-harness]
updated: 2026-08-03
---

## TL;DR

The author of Med-PaLM traces their entire path from "medical question answering" to "hypothesis generation". The core thesis is that **a single LLM call is system 1 thinking, whereas scientific discovery requires system 2**, and the way to push LLMs to system 2 is a multi-agent architecture. Methodologically, the talk explicitly acknowledges its lineage from AlphaGo: self-play is generalized into **scientific debate between agents**, hypotheses are ranked with ELO, and debate summaries are written back to shared memory to form a self-improvement loop. A parallel argument is that **generality is the real bottleneck**: [[AlphaFold]] is so powerful that it is equivalent to "millions of human scientist-years", yet Vivek deliberately draws it off the axes because it only takes protein sequences; a natural language interface is the one that can cover arbitrary scientific questions. The whole lecture uses six wet-lab-validated case studies (rather than benchmark scores) to support the incremental value of an agent harness over a base LLM.

## Key Contributions / Claims

- **The computational core of Co-Scientist is a while loop containing four methods**: generation → reflection → ranking → improvement, which run asynchronously and concurrently and communicate through shared memory. The input is a research goal + constraints + rubrics + seed directions + multimodal materials, and the output is a research proposal annotated with confidence levels and key uncertainties; the runtime scales dynamically from a few minutes to several weeks.
- **The generation agent relies on a "strategy library" rather than a single prompt**: hundreds of strategies are available for sampling, including literature-driven ones and **simulating a multi-turn conversation between two experts** inside the agent so that ideas emerge. The source of these strategies is interesting: the team listened to podcasts by Terrence Tao, David Deutsch and others, and abstracted "how human scientists think creatively" into prompt templates.
- **The ranking agent is the most ingenious part**: it organizes hypotheses into pairwise debate tournaments, judges the winner according to rubrics preset by the scientist, and after many matches computes **ELO scores**, yielding a reasonably reliable ranking without exhaustive comparison. Its second responsibility is **epistemic humility**: the real bottleneck is not a shortage of ideas but "which ones are worth spending time to validate", so the system must state its confidence, state the key uncertainties, and candidly say of low-ranked ones that "this path does not work". Its third responsibility is to write natural language debate summaries back to memory, forming a self-improvement loop logically isomorphic to self-play.
- **The strongest validation was a blind test**: over Thanksgiving 2024, Co-Scientist was given the same research goal as a team at Imperial College London (the mechanism of horizontal gene transfer in antimicrobial resistance, **not yet published** at the time). After running for two days, the system produced hypotheses that overlapped heavily with the team's 8-10 years of research, so much so that the PI's first reaction was to demand: "Did you peek at my email / my ChatGPT conversations?"
- **There is a clean comparison for the increment an agent harness adds over a base LLM**: in the Alzheimer's ACE inhibitor case, the MGH team arrived at a 9-step mechanistic cascade after years of work; Co-Scientist not only reproduced all 9 steps but also filled in a link the researchers themselves had missed (Bradykinin → B2R receptor → neurodegeneration), which was subsequently validated by a chase assay. Given the same question, Claude and GPT could only offer directionally correct high-level hypotheses and **could not fill in the mechanistic details** (the source gives a qualitative comparison, with no quantitative metrics).
- **Tool calls plug decades of accumulated work in the field into the reasoning chain**: in OCT4 optimization, the system generates sequences → calls [[AlphaFold]] to predict structural stability → refines based on the feedback, looping in silico for multiple rounds ([[De Novo Protein Design]]). On the drug repurposing track, Houston Methodist used it to find AML candidates (Kira6, effective across multiple cell lines with reasonable IC50), and Gary Peltz had it find epigenomic targets for liver fibrosis and propose an experimental plan; all 4 recommended drugs showed anti-fibrotic activity in human liver organoids ([[Drug Discovery]]).
- **"Breadth × depth" is a repeatedly distilled complementary framework**: liver fibrosis experts do not follow progress in cancer drugs, whereas AI can scan horizontally across multiple fields to discover cross-domain connections, and humans use their depth to judge whether a connection holds. The DHX9 / SRRM4 case goes a step further: the system not only offered a hypothesis but also **recommended who should validate the connection**, and one cold email led to the recipient retrospectively confirming it from existing genome-wide CRISPR screening data (expression of the two genes was significantly higher in the context of small cell lung cancer).
- **Safety is explicitly treated as a problem specific to multi-agent systems** ([[AI Safety]]): there are three layers of defense: intent filtering at the input (Vivek admits it is easily bypassed by rewording), runtime monitoring (if more than **10%** of ideas enter unsafe territory, the run is paused and the scientist is informed), and CBR and text safety tests inherited from the Gemini base model. The key claim is that **multi-agent systems significantly enlarge the attack surface**, with every agent interaction point being a potential vulnerability.
- **Two points of honesty about limitations**: (1) the system only benefits from more compute in the middle ground where "a well-defined search space exists": retrieval problems that are too simple do not need it, and for problems beyond the boundary of knowledge ("design a time machine"), no amount of compute helps; (2) **the bottleneck will soon shift to the validation side**: once hypothesis output exceeds the capacity of human wet labs, how to prioritize becomes a new problem; relatedly, the peer review system may need to be restructured (he states outright that he has no good answer).

## Related Topics

- Entities: [[Google DeepMind]] · [[AlphaFold]] · [[Demis Hassabis]] · [[Stanford University]] · [[Imperial College London]]
- Concepts: [[Multi-Agent]] · [[Agent Loop]] · [[Tool Use]] · [[Test-Time Compute]] · [[De Novo Protein Design]] · [[Drug Discovery]] · [[AI Safety]]
- [[AI Co-Scientist]]
- [[Med-PaLM]]
- [[Vivek Natarajan]]
- [[Claude (Anthropic)|Claude]]

## Related sources

- Adjacent lectures: [[CS25 L05 - Beyond Next-Token Pretraining]] · [[CS25 L07 - In-Weights vs In-Context Generalization]]
- Season opener: [[CS25 L01 - Transformer Landscape Overview]]
- Industry-side comparison: [[AI for Bio 9 Companies Research]] (the company-level landscape of how this lecture's hypothesis generation / protein design approach is being put into practice)

> For details, see the original: `source_path`.
