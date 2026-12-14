---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/08_Evaluation_Perception]]"
authors: 
venue: 
date: 
tags: [survey, evaluation, benchmark, embodied-ai, VLM]
updated: 2026-08-03
---

## TL;DR

Volume 08 of the vault's topic-by-topic survey suite (original in English): it compiles **2** surveys, namely the University of Maryland/USC large-scale review of VLM benchmark evaluation, and the panoramic embodied-intelligence survey on "aligning cyber space with the physical world". The main line of argument is that **evaluation is currently the most lagging link**: all 38 VLM benchmarks test perception and understanding, and not one tests the closed perception-action loop; meanwhile, evaluation on the embodied side is fragmented across mutually incommensurable suites such as LIBERO / CALVIN / R2R.

## Key contributions / claims

- **Ten-category taxonomy of VLM benchmarks** (Li, Wu et al.): visual text understanding, multilingual, visual math reasoning, OCR, chart understanding, text-to-image, hallucination, multimodal general intelligence, video understanding, visual reasoning/QA. Covers 57+ tasks, but **relies heavily on the multiple-choice format**, which correlates weakly with real capability.
- **Assessment of the architectural status quo**: SOTA VLMs have largely converged on a "decoder-only with a pretrained LLM as the backbone" form, rather than an encoder-decoder trained from scratch.
- **Three categories of risk named by the survey**: [[Hallucination]] (referring to objects that do not exist in the image), safety risks from jailbreaking, and fairness bias (training data skewed toward North American culture). The survey stresses that VLMs have brought into robotic systems types of risk that robots did not previously have (jailbreaking, reward hacking).
- **ARIO dataset standard** (Liu, Chen et al., IEEE/ASME Trans. Mechatronics): proposes a unified embodied data specification at a scale of about **3 million episodes / 258 series / 321,064 tasks**, targeting precisely the judgment that "high-quality robot data remains a bottleneck".
- **Four research axes of embodied intelligence**: embodied perception (visual SLAM, 3D scene understanding, active exploration, VLN, EQA), embodied interaction (language-guided grasping, CLIPort-style end-to-end), embodied agents (LLM task planning and action planning), and Sim-to-Real (listing **five pipelines**: Real2Sim2Real, TRANSIC, System ID, LangSim2Real, Domain Randomization).
- **Simulator lineage**: general-purpose [[Isaac Sim]] / PyBullet / [[MuJoCo]] / SAPIEN / Habitat, and real-scene-based VirtualHome / AI2-THOR / InfiniteWorld.
- **Dichotomy in VLN**: memory-based understanding vs. future-prediction-based, the latter being precisely the entry point for world models into navigation.
- **Four gaps synthesized by this volume**: ① a lack of embodied benchmarks that test the "perception-action loop" rather than perception alone; ② hallucination in embodied settings has physical consequences and requires dedicated evaluation; ③ fairness and cultural bias in robotic applications have not been addressed; ④ Sim-to-Real lacks a standardized evaluation protocol. It also points out that multi-robot collaboration is severely under-researched, and that models commonly overfit to simulation and fail against real sensor noise.

## Involves

- Entities: [[Isaac Sim]] · [[MuJoCo]] · [[LIBERO]] · [[CLIP]]
- Concepts: [[Hallucination]] · [[AI Safety]] · [[Algorithmic Bias]] · [[Agent Evaluation]] · [[Embodied Intelligence]] · [[Visual Language Navigation]] · [[SLAM]] · [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[System Identification]] · [[World Model]] · [[Large Language Model]]
- [[ARIO Dataset]]
- [[CALVIN]]
- [[SimplerEnv]]
- [[Vision-Language Model (VLM)]]

## Related sources

- [[Topic-by-Topic Survey Suite]] —— master card of the suite to which this volume belongs
- [[Survey 02 - VLA Models]] —— the architecture volume; this volume picks up the evaluation gaps it left open
- [[WorldEval]] —— world-model-driven policy evaluation, a direct response to the "lack of closed-loop benchmarks"
- [[Awesome Agent Evals]] —— list of agent evaluations (non-embodied counterpart for comparison)

> For details, see the original: `source_path`.
