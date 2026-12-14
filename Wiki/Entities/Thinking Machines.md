---
type: entity
category: org
aliases: [Thinking Machines, Thinking Machines Lab]
domains: [LLM & Deep Learning]
tags: [entity, org, multimodal, ai-lab]
updated: 2026-08-03
sources: 1
---
An AI research organization that appears in this vault as **the affiliation of the speaker for the CS25 V6 closing lecture**: Victoria Lin (victoria@thinkingmachines.ai) represented it in Lecture 9 of Stanford CS25 V6, speaking on native multimodal intelligence and the architectural philosophy of omni models.

## Key Facts

- **The speaker's career path is Meta AI → Thinking Machines**. The lecture notes appendix explicitly frames this lecture as a "practitioner's first-hand account", in contrast to the external survey perspective of CS336 L17; she says her former research group was "deeply involved in omni model development", and the works highlighted in this lecture, namely Chameleon (Chameleon Team 2024), Transfusion (Zhou et al. 2024), and [[Mixture-of-Transformers (MoT)]] (Liang et al. 2024), come from that line of work.
- **Main direction being pushed: Interaction Models** (slides 53–55). The thesis is that the current "multi-turn dialogue" paradigm is mismatched with the continuous, streaming nature of human perception and expression, so a **multi-stream, micro-turn** design is needed: the model continuously watches, continuously listens, and responds in real time, without waiting for the user to finish a whole turn; on the output side it generates both text and audio.
- **System 1 / System 2 dual track**: fast-reaction tasks run in the foreground to keep the interaction real-time and fluid, while time-consuming deep reasoning is handed to a background model. This is the core engineering claim of this direction.
- **An Interactivity Research Grant is open to external applicants** (thinkingmachines.ai/news/interactivity-research-grants/), soliciting work in this direction from the research community.
- The speaker's assessment of the current state (which can be read as the organization's positioning): multimodal LLMs are already quite mature in **digital information** scenarios (PDF text and figures, charts, code screenshots, visual agents), but spatiotemporal understanding, real-time perception, and robot control in the **physical world** are still far off; Interaction Models target precisely the latter.

## Related

- [[Mixture-of-Transformers (MoT)]]: representative work from the speaker's line of research
- [[Meta AI]]: the speaker's previous position and the origin of the three works above
- [[VQ-VAE]] · [[Chain-of-Thought]]: technical anchors discussed in this lecture
- [[Qwen-VL]]: used in the lecture as a point of comparison, representing mainstream "multimodal input + text output" products

## Appears in

- [[CS25 L09 - Natively Multimodal Intelligence]]
