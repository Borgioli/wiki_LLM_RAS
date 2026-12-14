---
type: entity
category: dataset
aliases: [DROID, DROID dataset, DROID robot manipulation dataset]
domains: [Robotics]
tags: [entity, dataset, manipulation, teleoperation, generalization]
updated: 2026-10-16
sources: 12
---
**DROID** (*A Large-Scale In-The-Wild Robot Manipulation Dataset*, 2025) is a real-robot manipulation dataset collected over 12 months across North America/Asia/Europe by 50 data collectors from 18 research institutions using **fully unified hardware**. It argues that **scene diversity drives generalization more than trajectory count does**.

## Key Facts

- **Unified hardware stack**: [[Franka Panda]] 7-DoF + Robotiq 2F-85 gripper + two Zed 2 external stereo cameras + one Zed Mini wrist camera + Meta Quest 2 teleoperation headset, the whole setup mounted on a mobile workstation so that collection could be moved between buildings. This is its most fundamental difference in approach from [[Open X-Embodiment]] (which aggregates existing heterogeneous data).
- **Scale**: **76k successful trajectories (about 350 hours)**, 564 unique scenes, 86 task verbs, spanning **52 buildings**; each episode includes three RGB-D streams, camera calibration (36k scenes) and natural-language instructions crowdsourced through tasq.ai (up to 3 independent annotations). Openly released under CC-BY 4.0.
- **Core experimental findings**: in co-training with [[Diffusion Policy]], DROID gives **+22% absolute success rate** over using in-domain data only; in OOD scenes it gives **+17%** over co-training with OXE. The paradigm used is 50/50 batch **co-training** on "small-scale in-domain + large-scale diverse data", rather than pretraining + fine-tuning.
- **Known limitations**: a single embodiment (Franka + 2F-85), so **cross-embodiment transfer cannot be studied**; 16k failed trajectories are excluded from the scale statistics (although failure data is valuable for safe learning and error recovery); the policy experiments used only one architecture, Diffusion Policy; the data is skewed toward home and office scenes.
- **Position in the field (scale comparison)**: [[Open X-Embodiment]] 1M+ trajectories / 22 embodiments · **DROID 76K** · BridgeData V2 60K · [[RT-1]] 130K episodes. It is one of the four major real-world datasets that appear by default in VLA surveys and efficiency surveys.
- **Downstream use**: NVIDIA released **Cosmos 3 Edge Policy (DROID)** along with Cosmos 3 Edge, a pick-and-place manipulation policy post-trained on DROID, with the complete post-training scripts included.

## Related

- [[Open X-Embodiment]] · [[EgoVerse]] · [[ARIO Dataset]] — three complementary routes to filling the data gap (cross-embodiment aggregation / egocentric human / unified teleoperation)
- [[Franka Panda]] · [[Teleoperation]] · [[Diffusion Policy]] · [[Robot Manipulation]]
- [[Cross-Embodiment Generalization]] · [[Embodiment Gap]] · [[Scaling Laws]] · [[Human Data]]

## Appears in

- [[Survey of Robotics Dataset Papers]] — the main card for the joint reading of DROID / [[EgoVerse]] / OXE
- [[Cosmos 3 Edge]] — Cosmos 3 Edge Policy (DROID)
- [[Survey 02 - VLA Models]] · [[Survey 04 - Manipulation]] · [[Survey 07 - Efficient VLA]] · [[Survey 09 - Collaborative Robots and Foundation Models]]
- [[Unified Robot Manipulation Survey - Paper Genealogy Map]]
- [[H-JEPA (Hierarchical JEPA)]] — used as a real-world corpus in which "the scene changes from episode to episode", which thereby exposes **slow-feature collapse**: ==**75%** of DROID's latent variance lies between episodes (only 28% for OGBench Cube)==, so a pure prediction objective pushes the encoder toward encoding scene identity, and performance is zero without an inverse dynamics term (see [[Representation Collapse]]). Because there is no simulator, all DROID results are **offline open-loop**, scored with Fréchet fidelity, with a separate section devoted to calibrating that metric. 📌 Also a very practical pitfall: ==DROID is recorded at 15 Hz, but its video containers are tagged as 60 fps, so a loader that derives the temporal stride from the tag samples at 1/4 of the configured rate==.
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — serves simultaneously as training data (92k episodes / 414 video hours / 138 action hours), **holdout evaluation set** (one of the two scaling-law curves is fitted on the DROID holdout) and **real-robot platform** (single-arm [[Franka Panda|Franka]] + external left camera + wrist camera). ⚠️ The paper points out that its verb distribution is skewed: =="lift"-type verbs are severely underrepresented in DROID (the dataset is mainly pick-and-place)==, which is used to explain why the text-conditioned VLA baseline scores 0% on Object Lift.
- [[HWM (Hierarchical Planning with Latent World Models)]] — together with RoboSet, about **130 hours** of unlabeled real-robot manipulation data used to train that paper's real-robot world model (==about **77×** less than the VLA baseline==), and also the data source for its long-horizon prediction error experiments (low level vs. high level). The real-robot evaluation platform reuses the DROID deployment setup of VJEPA2-AC (7-DoF [[Franka Panda|Franka]] + two-finger gripper).
- [[VPP2]] — one of the single-arm robot training corpora
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] — the 10K training clips for robot pose conditioning come from DROID
