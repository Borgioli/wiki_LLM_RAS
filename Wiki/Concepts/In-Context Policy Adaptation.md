---
type: concept
aliases: [In-Context Policy Adaptation, In-Context Adaptation]
domains: [Robotics]
tags: [concept, vla, in-context-learning, cross-embodiment, manipulation]
updated: 2026-11-02
sources: 3
---

Definition: enabling a robot policy to adapt to a new robot or environment at deployment time **without updating any parameters**, simply by using the recent execution history of the current episode (a sequence of observation-action chunks) as context. It is analogous to in-context learning in large language models: the history chunks act as an **implicit embodiment identifier**, encoding the behavioral profile of the current episode (velocity patterns, grasping strategy, kinematic signature).

## Why It Matters
- It provides a **dynamic intra-episode adaptation signal** that static prompt labels cannot: in [[Qwen-RobotManip]], it improves robustness to LIBERO-Plus Robot (initial state) perturbations by +8.4 and Camera perturbations by +2.7, with dimensions that require kinematic priors, such as camera/robot perturbations, benefiting the most.
- It is a lightweight way to realize [[Cross-Embodiment Generalization]]: instead of fine-tuning for each robot, the history implicitly identifies the robot's kinematic signature.

## Variants / Lineage
- **Injection method**: unified (context tokens are appended to the end of the VLM input and processed jointly through causal self-attention; the default) vs dual (injected directly into the action head; shallow, but saves VLM context).
- **stochastic context sampling (critical)**: if the most recent H chunks are always provided, the model collapses into the shortcut of "copying the latest action" (low training loss but poor success rate); sampling from random positions in the episode instead forces it to learn a behavioral profile spanning the whole episode.
- Implementation cost: more [[Flow Matching|denoise]] steps are needed (4→10) to decode the more complex action distribution; the all-zero padding at the start causes hesitation, so both context-conditioned and context-free versions are released.

## vs.
- Compared with [[Supervised Fine-Tuning|few-shot SFT]]: the latter updates parameters to adapt to a new domain; in-context adaptation updates no parameters and relies on context.
- Compared with static [[Embodiment]] prompt labels: labels provide only a coarse category identity, whereas in-context adaptation provides dynamic behavioral dynamics.
- Compared with in-context imitation learning ([[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation|Instant-Fold]]): both rely on context without updating parameters, but the source and purpose of the context differ. The context on this page is the **execution history of the current episode**, used to implicitly identify the embodiment; the context in ICIL is **keyframes from another demonstration**, used to specify how the task should be done.

## Related
- [[Vision-Language-Action Model (VLA)]] · [[Cross-Embodiment Generalization]] · [[Embodiment]] · [[Flow Matching]] · [[Foundation Model]]

## Appears in
- [[Qwen-RobotManip (paper)]]
- [[Claude Plays Robotics]] (short-horizon in-context error correction is the main source of generational gains; long-term strategies are rare)
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] - for contrast: demonstration-conditioned ICIL, where the context specifies how to perform the task rather than adapting to the embodiment
