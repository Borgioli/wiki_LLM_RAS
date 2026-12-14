---
type: concept
aliases:
  - Affordance
domains:
  - Robotics
tags:
  - perception
  - action-representation
  - grounding
  - robot-learning
updated: 2026-06-25
sources: 7
---

**Affordance** originates from Gibson's (1979) ecological psychology: the **opportunities for action** that an object/scene **offers** to a particular agent ("what can I do with this?"). In robot learning, affordances are usually made concrete as **action-relevant spatial representations**, such as keypoints, bounding boxes, semantic segmentation masks, and maps of interactable regions (affordance maps), which connect visual perception directly to action execution.

## Why It Matters

- **Perception-action bridging**: Compared with predicting complete trajectories, predicting affordances ("where to grasp") generalizes more easily: the handles of differently shaped cups all belong to the same class of affordance, but the trajectories are entirely different.
- **A variant of [[Action Tokenization]]**: Some VLA methods use affordance keypoints as action tokens, so that the LLM outputs "contact points" rather than joint angles, improving interpretability and generalization.
- **Surgical scenarios**: The affordances of surgical tools (grasp points, insertion directions) are prerequisites for autonomous operation by surgical robots; systems such as [[STAR (Smart Tissue Autonomous Robot)]] need to detect the affordances of suturable tissue regions in real time.
- In LLM + robot systems such as **[[SayCan]]**, the affordance model is responsible for evaluating the feasibility of language instructions in the current scene and is a key module for "grounding".

## Variants / Lineage

- **Keypoint affordance**: Predicts the coordinates (2D or 3D) of contact keypoints for the hand/tool.
- **Affordance Map**: A pixel-level heatmap of interaction probability, e.g., Where2Act.
- **6D pose affordance**: Predicts grasp poses (SO(3)×R³), with methods such as GraspNet.
- **Language-conditioned affordance**: Generates the corresponding affordance from a natural language instruction ("open the drawer"), integrated with an LLM.
- **Implicit Affordance**: In VLAs, the policy learns affordances implicitly without predicting them explicitly, e.g., [[RT-2]].

## vs.

- Versus **full trajectory prediction**: Trajectory prediction models the entire motion sequence and has low data efficiency; affordance predicts only key spatial locations, giving stronger generalization but weaker fine-grained control.
- Versus **[[Action Chunking]]**: Action Chunking is a decomposition along the temporal dimension (predicting k steps); affordance is an abstraction along the spatial dimension ("where to move"). The two can be combined.
- Versus **object detection (e.g., [[YOLOv8]])**: Object detection identifies object categories and positions, while affordance goes further and gives the *usable parts* of that object for the current task. It is a higher-level abstraction on top of detection.

## Related

- [[Action Tokenization]] — affordance is one form of action token in VLAs
- [[Vision-Language-Action Model (VLA)]] — an application setting for affordance combined with LLMs
- [[Robot Manipulation]] — the core application domain of affordance
- [[STAR (Smart Tissue Autonomous Robot)]] — application of affordance in surgical scenarios
- [[YOLOv8]] — the underlying object detection layer, the perceptual basis for affordance
- [[Embodied Intelligence]] — affordance is a manifestation of embodied perception-action coupling
- [[Pick and Place]] — a basic task directly supported by affordance
- [[Value Function]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[Embodied Intelligence - Synergy of Morphology, Action, Perception, and Learning]]
- [[World Action Models - A Survey]] (one of the four types of predictive substrate Φ: affordance map, e.g., value/mask/heatmap)
