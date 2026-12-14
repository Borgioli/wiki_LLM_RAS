---
type: entity
category: person
aliases:
  - Ken Goldberg
  - Kenneth Goldberg
domains: [Robotics, Surgery Robotics]
tags:
  - person
  - robotics
  - grasping
  - cloud-robotics
updated: 2026-10-28
sources: 6
---

Professor with a joint appointment in UC Berkeley's Department of Industrial Engineering and Operations Research (IEOR) and EECS, head of the AUTOLAB laboratory, best known for the Dex-Net (Dexterous Network) grasping system and the concept of Cloud Robotics.

## Key facts

- Proposed the Dex-Net series (from 2017): uses large-scale synthetic data and deep learning to predict robot grasp quality, a milestone in data-driven grasping research
- Advocates Cloud Robotics: moving computation, maps, and experience to a shared cloud so that robots can "share intelligence"
- AUTOLAB has incubated many research efforts in robotic surgery, grasping, and deformable object manipulation
- Also an artist and media commentator who frequently writes about AI ethics and the future
- Long-term collaboration with Berkeley colleagues such as [[Sergey Levine]], jointly advancing large-scale data initiatives such as [[Open X-Embodiment]]

## Related

- [[Robot Manipulation]]
- [[Sergey Levine]]
- [[Open X-Embodiment]]
- [[Imitation Learning]]
- [[Human Data]]

> 💡 **UC Berkeley is a contributing institution of [[Open-H-Embodiment]]**: repository `Surgical/ucberkeley/debridement_lerobot` -- surgical debridement is precisely one of AUTOLAB's classic task lines on the [[dVRK (da Vinci Research Kit)|dVRK]].
> (The attribution is inferred from the institution directory + task name and has not been verified against the files in the dataset.)

## Appears in

- [[RM L17 - Deep Perception and Pose Estimation]] -- Dex-Net / GPD learning-based grasping
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Open-H-Embodiment]] (UC Berkeley contributed a debridement dataset)
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] -- last author (Hwang et al., T-ASE 2022): after fiducial + LSTM calibration, the dVRK achieved 120/120 on all three FLS peg transfer variants; compared with surgical residents, it was on par in accuracy, faster in the bimanual setting, and had zero collisions
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] -- last author (Hwang et al., RA-L 2020): dVRK wrist calibration using $20 spheres + a depth camera, peg transfer 39.4% → 96.7%
