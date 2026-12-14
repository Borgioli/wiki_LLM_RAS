---
type: entity
category: system
aliases: [Voyager, Voyager Agent]
domains: [Robotics, LLM & Deep Learning]
tags: [entity, llm-agent, lifelong-learning, code-as-action, minecraft]
updated: 2026-08-03
sources: 1
---
**Voyager** is the first LLM-driven **embodied lifelong learning agent**, running in Minecraft: it uses GPT-4 to generate executable code as its action space, and continually expands its own skill library through repeated round trips with the environment. It is a flagship work of the "LLM-as-designer" research line at [[NVIDIA GEAR]].

## Key Facts

- **Three modules**: ① **automatic curriculum** —— GPT-4 progressively proposes the next task based on the current state and the skills already mastered; ② **skill library** —— an **executable code repository** retrieved via vector embeddings, which supports skill composition and mitigates catastrophic forgetting; ③ **iterative prompting** —— with code as the action space, programs are repeatedly revised using environment feedback, error tracebacks, and self-verification.
- **Results**: compared with ReAct / Reflexion / AutoGPT, it obtains **3.3×** more unique items, unlocks the tech tree **15.3×** faster, and can solve new tasks zero-shot in a brand-new world.
- **Position in the vault's lineage**: [[Survey of NVIDIA Papers]] groups it with [[Eureka]] (an LLM automatically synthesizes RL reward functions), DrEureka (which extends Eureka to generating domain randomization configurations for sim-to-real), and NitroGen (a 40,000-hour gamepad-overlay dataset spanning 1000+ games) as one branch of "LLM-driven automated pipelines" —— what they have in common is **using language models to replace manual engineering of rewards/curricula/skill code**.
- **It does not touch a real physical body**: unlike the humanoid whole-body control and dexterous manipulation data generation covered in the same survey, Voyager lives entirely inside a game world; what it validates is the mechanism of "code as action + skill library accumulation", not [[Sim-to-Real Transfer]].
- **Structural limitation**: its capability ceiling is capped by the underlying GPT-4 —— the survey explicitly lists "strong dependence on pretrained LLMs/VLMs" as a shared weakness of this line, and **once the API changes, results may not be reproducible**.

## Related

- [[Eureka]] · [[NVIDIA GEAR]] · [[NVIDIA]] —— the same LLM-as-designer line
- [[Large Language Model]] · [[Agent Loop]] · [[Multi-Agent]] · [[Chain-of-Thought]]
- [[Robot Learning]] · [[Reinforcement Learning]] · [[Foundation Model]]

## Appears in

- [[Survey of NVIDIA Papers]] —— (e) LLM-driven pipelines
