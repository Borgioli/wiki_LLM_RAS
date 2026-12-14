---
type: entity
category: system
aliases: [AI Co-Scientist, Co-Scientist, Scientific Assistant Agent]
domains: [LLM & Deep Learning]
tags: [entity, system, multi-agent, ai-for-science, hypothesis-generation]
updated: 2026-08-03
sources: 1
---
A **multi-agent system for scientific hypothesis generation** from [[Google DeepMind]], built by the team of [[Vivek Natarajan]] (author of [[Med-PaLM]]) after it pivoted from "medical question answering" to "hypothesis generation". Core thesis: a single LLM call is system 1 thinking, scientific discovery requires system 2, and the way to reach system 2 is a [[Multi-Agent]] architecture.

## Key Facts

- **Architecture = a while loop over four methods**: generation → reflection → ranking → improvement, all four running **asynchronously and concurrently** and communicating through shared memory ([[Agent Loop]]). The input is a research goal + constraints + rubrics + seed directions + multimodal material; the output is a research proposal annotated with confidence levels and key uncertainties. Run time scales from a few minutes to several weeks with problem complexity. The design philosophy in one sentence: "the scientist is always in the driver's seat".
- **Methodological lineage from AlphaGo**: self-play is generalized into **scientific debate between agents**, and debate summaries are written back to shared memory to form a self-improvement loop, which is logically isomorphic to self-play.
- **The generation agent relies on a "strategy library" rather than a single prompt**: hundreds of strategies are available for sampling, including literature-driven strategies and **simulating a multi-turn conversation between two experts** inside the agent so that ideas emerge. The source of the strategies is unusual: the team listened to podcasts with Terrence Tao, David Deutsch and others, and abstracted "how human scientists think creatively" into prompt templates.
- **The ranking agent uses ELO**: hypotheses are paired into debate matches, winners are judged against rubrics preset by the scientist, and ELO scores are computed after many matches, giving a reasonably reliable ranking without exhaustive comparison. Its second responsibility is **epistemic humility**: the bottleneck is not a shortage of ideas but "which ones are worth the time to validate", so it must state its confidence explicitly, state the key uncertainties, and admit frankly for low-ranked ones that "this path does not work".
- **The foundation is Gemini**, making full use of three of its capabilities: long context (reading large volumes of literature and past debate summaries), multimodality (PDFs/figures) and [[Tool Use]].
- **Blind test: antimicrobial resistance**. Over Thanksgiving 2024, a controlled comparison was run with a team at Imperial College London: the same research goal (the mechanism of horizontal gene transfer), with the other team's results **not yet published** at the time. The hypothesis the system produced after running for two days overlapped heavily with their 8–10 years of research, and the PI's first reaction was to demand, "Did you peek at my email?"
- **There is a clean comparison for what the agent harness adds over a base LLM**: in the Alzheimer's ACE inhibitor case, years of work by an MGH team yielded a 9-step mechanistic cascade; Co-Scientist reproduced all 9 steps and also filled in a link the researchers themselves had missed (Bradykinin → B2R receptor → neurodegeneration), later validated by a chase assay. Given the same question, Claude and GPT could only offer high-level hypotheses that were roughly right in direction and **could not fill in the mechanistic details** (a qualitative comparison, with no quantitative metrics).
- **The toolchain is wired into the reasoning loop**: in OCT4 optimization, it generates sequences → calls [[AlphaFold]] to predict structural stability → refines based on the feedback ([[De Novo Protein Design]]). On the [[Drug Discovery]] side, Houston Methodist used it to find an AML candidate (Kira6), and Gary Peltz had it search for epigenomic targets in liver fibrosis; all 4 drugs it recommended showed anti-fibrotic activity in human liver organoids.
- **The DHX9 / SRRM4 case**: the system not only gave a hypothesis but also **recommended whom to contact to validate it**. One cold email got the recipient to confirm it retrospectively from existing genome-wide CRISPR screening data (expression of the two genes was significantly higher in the context of small cell lung cancer).
- **Safety is treated as a problem specific to multi-agent systems** ([[AI Safety]]): three layers of defense: input-side intent filtering (Vivek admits it is easily bypassed through rewording), runtime monitoring (if more than **10%** of ideas enter unsafe territory, the run is paused and the scientist is informed), and safety testing inherited from the Gemini base model. Key claim: **multi-agent systems significantly enlarge the attack surface**.
- **Two honest limitations**: ① it benefits from more compute only in the middle ground where "a well-defined search space exists": overly simple retrieval problems do not need it, and for problems beyond the boundary of knowledge no amount of compute helps; ② **the bottleneck quickly shifts to the validation end**: once hypothesis output exceeds wet-lab capacity, how to prioritize becomes the new problem.

## Related

- [[Multi-Agent]] · [[Agent Loop]] · [[Tool Use]] · [[Test-Time Compute]]
- [[Vivek Natarajan]] · [[Med-PaLM]] · [[Google DeepMind]]
- [[AlphaFold]]: called by it as a tool; in the talk it is deliberately drawn off the "generality" axis (it only takes protein sequences)
- [[De Novo Protein Design]] · [[Drug Discovery]] · [[AI Safety]]

## Appears in

- [[CS25 L06 - Collaborative AI Agents in Science and Medicine]]
