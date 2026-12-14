---
type: entity
category: system
aliases:
  - pi-0
  - π₀
  - π0
  - pi0
  - π0.7
  - π0.5
  - π₀.₅
  - π₀ (pi-zero)
  - pi-zero
domains:
  - Robotics
  - Interview Prep
  - Surgery Robotics
tags: []
updated: 2026-11-02
sources: 25
---

A [[Flow Matching]] VLA released by [[Physical Intelligence]], with 50 Hz high-frequency continuous control and support for multi-stage complex manipulation tasks. It is currently (2025-2026) one of the strongest representatives of general-purpose robot policies; π0.7 is the strongest signal in the compositional generalization direction in 2026.

## Key facts

- **Release**: Physical Intelligence (π); first published as a blog post/preprint in October 2024.
- **Architecture**: PaliGemma (3B VLM) as the vision-language understanding backbone + a flow matching ([[Flow Matching]]) diffusion policy head that outputs continuous actions.
- **Control frequency**: 50 Hz, far exceeding [[RT-2]] (~3 Hz) and [[OpenVLA]] (~6 Hz), meeting the demands of dexterous manipulation.
- **[[Action Chunking]]**: inherits the idea of [[ACT (Action Chunking with Transformers)]], predicting a multi-step action chunk each time.
- **Training data**: large-scale mixed data across robot embodiments; training assisted by [[Privileged Learning]].
- **π0.7** (2026): surpasses publicly disclosed comparable systems on compositional generalization evaluations (compound tasks of 100+ steps) (the specific benchmarks are not fully disclosed), and is regarded as a key milestone toward [[Full-Stack Robotics]].
- **Relationship to [[Diffusion Policy]]**: the policy head of π₀ can be viewed as a [[Flow Matching]] upgrade of Diffusion Policy, with more stable training and faster speed.
- **Competitors**: [[GR00T N1]] (NVIDIA humanoid), [[OpenVLA]] (community benchmark); π₀ leads in dexterous manipulation.
- Company background: [[Physical Intelligence]] was founded by former Google Brain / DeepMind researchers, with [[Sergey Levine]] involved as an advisor.

## Related

- [[Flow Matching]] — the core generation method of the π₀ policy head
- [[Action Chunking]] — inherited from [[ACT (Action Chunking with Transformers)]]
- [[ACT (Action Chunking with Transformers)]] — direct predecessor
- [[Diffusion Policy]] — a closely related paradigm for the policy head
- [[Vision-Language-Action Model (VLA)]] — the paradigm π₀ belongs to
- [[Transformer]] — backbone architecture
- [[Open X-Embodiment]] — one of the sources of cross-embodiment training data
- [[OpenVLA]] — community benchmark, the main comparison target for π₀
- [[GR00T N1]] — competing system
- [[Physical Intelligence]] — releasing organization
- [[Sergey Levine]] — advisor / related researcher
- [[Imitation Learning]] — training framework
- [[Cross-Embodiment Generalization]] — an important evaluation dimension for π₀
- [[Full-Stack Robotics]] — the ultimate goal that π0.7 points toward
- [[Mixture-of-Transformers (MoT)]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[RL Post-Training (for VLA)]]
- [[Real-Time Chunking (RTC)]]
- [[SimplerEnv]]
- [[LeRobot]] — the data format and training entry point used when the community fine-tunes this series
- [[Demonstration Data Curation]] — the data-side failure that most often bites when fine-tuning π0.5 (idling in demonstrations gets cloned as "not moving")

## Appears in

- [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] (source card for the VLA lineage)
- [[Qwen-RobotManip (paper)]] (π₀.₅ is the main comparison baseline throughout)
- [[Flow Matching for Generative Modeling]]
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
- [[LeRobot Dataset Editor]] — in the context of "fine-tuning π0.5", points out that idle demonstration frames will be faithfully learned by the policy
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — appears as a **contextual reference** (π₀-FAST and π₀.₅): reported alongside RoboJEPA's image-goal planning on three tasks on Franka/DROID. ⚠️ **The paper itself says this is not a fair comparison** (the VLAs use text instructions and were fine-tuned on DROID, whereas RoboJEPA uses a single image goal and was pretrained on a mixture that includes DROID). Interestingly, the baselines' performance profile follows no obvious logic: ==π₀.₅ scores **53%** on the hardest task, Pick&Place, but **0%** on Object Lift==, which the authors attribute to "lift"-type verbs being severely underrepresented in [[DROID]].
- [[HWM (Hierarchical Planning with Latent World Models)]] — π₀-FAST-DROID and π₀.₅-DROID appear as VLA comparisons in the real-robot table (P&P Cup 52% / 68%, Box 18% / 36%, drawer not reported). ⚠️ **The comparison is not like-for-like, and the paper says so** (the π series uses **language** goals, HWM uses a **single image** goal, and ==HWM has about **77×** less training data==); the authors only claim it is "competitive in the evaluated setting" (π₀.₅ 68% vs HWM 70%). Octo, under the same image-goal supervision, scores 0%/0%.
- [[SimRetract - Zero-Shot Sim-to-Real Retractor Take-Over]] — fine-tunes π₀ on **1500 purely simulated demonstrations** (two streams of masked RGB-D occupy the camera slots, joints + plane normal vector occupy the state, with one fixed language instruction) and deploys it zero-shot on a real WidowX AI: open-surgery retractor take-over at 90% grasp / 78% hold. Comparisons within the same framework: SmolVLA 74% / 54%, ACT 48% / 16%, with the gap coming mainly from poorer learning already in simulation rather than from transfer; about 0.087 s per query on an RTX 5090
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] — real-robot mean on par with π0.5 (17.50 vs 17.25 / 20)
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: three-expert MoT for video / code / action with joint denoising; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)
