---
type: entity
category: org
aliases: [Qwen Team, Qwen, Tongyi, Tongyi Qianwen, Alibaba Tongyi Lab, Tongyi Lab]
domains: [Robotics, LLM & Deep Learning]
tags: [entity, org, alibaba, qwen, foundation-model]
updated: 2026-06-21
sources: 17
---

The Qwen team under Alibaba's Tongyi Lab develops the Qwen series of large language and multimodal models ([[Qwen-VL]], etc.), and in 2026-06 launched the three-part **Qwen-Robot Suite** for embodied intelligence.

## Key facts
- **Qwen-Robot Suite (released together on 2026-06-16/17)** = [[Qwen-RobotNav]] (navigation, VLN) + [[Qwen-RobotManip]] (manipulation, VLA) + [[Qwen-RobotWorld]] (video world model), with the main blog entry at `qwen.ai/blog?id=qwen-robotsuite`.
- The three share a methodology: **VLM backbone ([[Qwen-VL]] family) + unified interface + large-scale heterogeneous data alignment**; their author lists overlap heavily (Jiazhao Zhang, Gengze Zhou, Xiong-Hui Chen, Chenfei Wu and others span multiple papers).
- Each has its own vehicle for the unified interface: RobotManip = canonical vector + [[Camera-Frame Action Representation]]; RobotNav = language tags + token knobs; RobotWorld = natural-language actions.
- The team also develops surrounding tools such as the upper-level planning model Qwen3.6-Plus (the planner in the RobotNav agentic system) and Qwen-Image-Edit (sim2real style transfer).
- Limited to early real-robot testing; no timeline for broad release of weights/API/license had been announced (as of the report's publication).

## Related
- [[Qwen-VL]]
- [[Qwen-RobotNav]] · [[Qwen-RobotManip]] · [[Qwen-RobotWorld]]
- [[NVIDIA]] (Isaac Sim / PhysicalAI data source) · [[Open X-Embodiment]]
- [[Foundation Model]] · [[Vision-Language-Action Model (VLA)]] · [[World Model]]
- [[DeepSeek]]
- [[DeepSeek-V3]]
- [[Mamba]]

## Appears in
- [[Qwen-RobotNav (paper)]] · [[Qwen-RobotManip (paper)]] · [[Qwen-RobotWorld (paper)]]
- [[Robotics]]
- [[Claude Plays Robotics]] (Qwen as a comparison model for the robot controller)
