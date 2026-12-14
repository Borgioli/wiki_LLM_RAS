---
type: entity
category: system
aliases: [Med-PaLM, Med-PaLM 2, Medical PaLM]
domains: [LLM & Deep Learning]
tags: [entity, medical-ai, llm, benchmark, google-deepmind]
updated: 2026-08-03
sources: 1
---
**Med-PaLM** is a large language model obtained by Google (whose team was later merged into [[Google DeepMind]]) through medical fine-tuning on the PaLM base model. Led by [[Vivek Natarajan]], it was published in *Nature* in 2023. It was among the earliest AI systems to reach a "passing-level" score on United States Medical Licensing Examination (USMLE)-style benchmarks, and the subsequent version, Med-PaLM 2, went further to reach "expert level".

## Key Facts

- **Positioning**: medical question answering and summarization, not a diagnostic system. The core result is pass-level (Med-PaLM) → expert-level (Med-PaLM 2) on USMLE-style benchmarks.
- **Timeline**: the Nature paper in 2023; in October of the same year Vivek gave a talk on this topic at Stanford -- and it was right after that talk that a single email from Stanford professor Gary Peltz ("LLMs have read massive amounts of scientific and medical text; can they do **hypothesis generation**?") turned the whole research line around.
- **Base model limitations of the era**: at the time the team was still using the PaLM series (the predecessor of Gemini), [[Hallucination]] was a serious problem, and "hypothesis generation" was widely regarded as an ability exclusive to the scientific elite. The reaction inside the team was almost unanimously "we are not ready yet".
- **The first agentic prototype (2023)**: using the PaLM of the time, they built a scaffold with tool access (searching databases, reading literature, generating hypotheses) -- before the term "agent" became popular. One hypothesis that the system proposed about a variant of a rare disease was validated by Gary with a **mouse CRISPR knock-in experiment**, and was eventually published in *Advanced Science*.
- **The fundamental limitation it exposed**: a single LLM call is **system 1** thinking, whereas scientific discovery requires **system 2** -- the good ideas of top scientists come from "aha" moments after long immersion. This judgment led directly to the multi-agent architecture of [[AI Co-Scientist]].
- **Place in the lineage**: Med-PaLM represents the end point of the path of "tuning an LLM into a stronger medical question answerer"; the next step was not to keep tuning the model, but to change the harness. The entire CS25 L06 lecture is a retrospective on this turn.

## Related

- [[Vivek Natarajan]] -- lead researcher
- [[AI Co-Scientist]] -- the direct successor after Med-PaLM: a shift from "answering questions" to "generating hypotheses"
- [[Google DeepMind]] · [[AlphaFold]] -- a contrast, within the same organization, between the two routes of "general-purpose natural language interface" and "specialized scientific model"; Vivek deliberately drew AlphaFold outside the generality axis
- [[Hallucination]] -- the main technical obstacle holding back this route at the time
- [[Large Language Model]] · [[Multi-Agent]]

## Appears in

- [[CS25 L06 - Collaborative AI Agents in Science and Medicine]]
