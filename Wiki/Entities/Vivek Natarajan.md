---
type: entity
category: person
aliases: [Vivek Natarajan]
domains: [LLM & Deep Learning]
tags: [entity, person, ai-for-science, medical-ai, multi-agent]
updated: 2026-08-03
sources: 1
---
**Vivek Natarajan** —— [[Google DeepMind]] research scientist, working deeply at the intersection of AI, science, and medicine; lead researcher on [[Med-PaLM]] / Med-PaLM 2, who later moved his research direction entirely from "medical question answering" to "scientific hypothesis generation" and led [[AI Co-Scientist]].

## Key Facts

- **[[Med-PaLM]] (2023, Nature)** was his starting point: a medically fine-tuned LLM that was the first to reach a "passing level" on USMLE-style benchmarks, with the updated version reaching "expert level".
- **The turning point was an email**: in October 2023, after he gave a talk on Med-PaLM at Stanford, Stanford professor Gary Peltz asked whether an LLM could be used for **hypothesis generation** (predicting the causative genes of rare diseases). The team's unanimous reaction at the time was "we're not ready yet" —— they were still using the PaLM series, hallucinations were severe, and hypothesis generation was regarded as "a capability exclusive to the scientific elite". He still decided to take the plunge.
- **Core argument one: a single LLM call is system 1, and scientific discovery needs system 2**. He cited the experience of top scientists —— the best ideas come from the "aha moment" after long immersion and waiting, which is entirely different from a single quick response. The way to push an LLM to system 2 is a multi-agent architecture ([[Multi-Agent]] · [[Agent Loop]]).
- **Core argument two: generality is the real bottleneck**. He deliberately drew [[AlphaFold]] **outside the axes** of his chart of scientific AI —— not because it is not powerful enough, but because it only consumes protein sequences. **Natural language is the interface that can cover arbitrary scientific questions**, just as the human brain relies on language to understand problems across domains.
- **The methodology explicitly descends from AlphaGo**: self-play is generalized into **scientific debate between agents**, hypotheses are ranked with ELO, and natural-language debate summaries are written back to shared memory to form a self-improvement loop.
- **He treats epistemic humility as a design principle**: the real bottleneck is not a shortage of ideas but "which ones are worth spending time to validate", so the system must state its confidence, state the key uncertainties, and be candid that low-ranked ones do not work out.
- **The validation he values most is blind testing rather than benchmark scores**: over Thanksgiving 2024, Co-Scientist was given the same research goal as the Imperial College London ([[Imperial College London]]) team (horizontal gene transfer in antimicrobial resistance, unpublished at the time), and the hypothesis it produced in two days overlapped heavily with their 8–10 years of research —— the PI's first reaction was to demand, "Did you peek at my email?"
- **The clean comparison he gave of an agent harness vs. a base LLM**: in the Alzheimer's ACE inhibitor case, Co-Scientist reproduced the 9-step mechanistic cascade that the MGH team had arrived at over many years, and also filled in a link the researchers themselves had missed (Bradykinin → B2R → neurodegeneration); given the same question, Claude and GPT could only offer high-level hypotheses that were roughly right in direction and **could not fill in the mechanistic details** (a qualitative comparison, with no quantitative metrics).
- **The "breadth × depth" complementarity framework**: AI scans horizontally across many fields to find cross-domain connections, and humans use depth to judge whether those connections hold. In the DHX9 / SRRM4 case, the system also **recommended who should validate the connection**, and one cold email yielded the recipient's retrospective confirmation from existing genome-wide CRISPR screening data.
- **On safety, he explicitly treats multi-agent as raising its own distinct problems** ([[AI Safety]]): input-side intent filtering (which he admitted is easily bypassed by rewording), runtime monitoring (if more than 10% of ideas enter unsafe territory, pause and notify the scientist), and safety testing inherited from the base model. The key claim is that **multi-agent significantly expands the attack surface**.
- **Two points of candor**: ① the system benefits from compute only in the middle ground "where there is a well-defined search space"; problems that are too simple or beyond the boundary of knowledge will not work; ② **the bottleneck will soon shift to the validation side**, and the peer review system may need to be restructured —— he said outright that he has no good answer. When asked about token consumption, he brushed it off with a joke, "I'll tell you when we're not recording", and gave no figures.

## Related

- [[AI Co-Scientist]] · [[Med-PaLM]] · [[Google DeepMind]]
- [[Multi-Agent]] · [[Agent Loop]] · [[Tool Use]] · [[Test-Time Compute]]
- [[AlphaFold]] · [[De Novo Protein Design]] · [[Drug Discovery]]
- [[AI Safety]] · [[Imperial College London]]

## Appears in

- [[CS25 L06 - Collaborative AI Agents in Science and Medicine]]
