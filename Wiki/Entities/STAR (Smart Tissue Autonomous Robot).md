---
type: entity
category: system
aliases:
  - STAR
  - STAR (Autonomous Surgical Robot)
  - Smart Tissue Autonomous Robot
domains:
  - Surgery Robotics
tags:
  - autonomous-surgery
  - soft-tissue
  - laparoscopic
updated: 2026-09-28
sources: 5
---

STAR (Smart Tissue Autonomous Robot) is an autonomous soft-tissue surgical robot developed at [[Johns Hopkins University]]. In 2022 it published a landmark result in *Science Robotics*: the first laparoscopic intracorporeal small-bowel anastomosis (LARS) performed in four live pigs, with minimal human intervention throughout. This marked the formal transition of autonomous soft-tissue surgery from ex vivo demonstrations to in vivo validation.

## Key facts

- **Publication**: Hamed Saeidi, Justin D. Opfermann, Michael Kam, Shuwen Wei, Simon Leonard, Michael H. Hsieh, Jin U. Kang, [[Axel Krieger]], *Science Robotics* 7:eabj2908 (2022)
- **Institution**: [[Johns Hopkins University]]
- **Core task**: laparoscopic-assisted bowel anastomosis (LARS), i.e. continuous suturing of the anastomosis, which is a [[Deformable Object Dynamics]] problem
- **Perception module**: near-infrared fluorescence (NIRF) tissue tracking + stereo vision; capable of real-time compensation for soft-tissue deformation
- **Planning framework**: hierarchical task planning + visual servoing, approaching [[Levels of Autonomy (LASR)]] L3–L4

> ⚠️ Contradiction: the statements "approaching L3–L4" and "L3+ milestone" originally on this page are inconsistent with the [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)|J Robot Surg 2026 review]]. Table 3 and the main text of that review assign **2016 = L2, 2022 = L2–3** ("Both are level-2 achievements": a single task, executed autonomously, under human supervision).
>
> ✅ Corrected (2026-09-28): this page originally listed the authors of the 2022 result as "Swaroop Vedula, Axel Krieger et al.". Verification against Crossref (doi:10.1126/scirobotics.abj2908) shows that the authors are Saeidi, Opfermann, Kam, Wei, Leonard, Hsieh, Kang, Krieger, consistent with ref 17 of the J Robot Surg 2026 review; **Vedula is not on the author list**.
- **Benchmark role**: [[ORBIT-Surgical]] includes STAR manipulation tasks in its GPU-parallel simulation evaluation
- **Two generations of milestones** (according to Table 3 of the [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)|J Robot Surg 2026 review]]): **2016** (Shademan et al., *Sci Transl Med*), supervised autonomous suturing and bowel anastomosis in open surgery, on live pigs + ex vivo tissue, with suture consistency and leak pressure superior to both expert manual and robot-assisted surgery; **2022** (Saeidi et al., *Sci Robot*), laparoscopic, live pigs, 1-week survival, with the operator choosing from autonomously generated plans
- **Lineage extension**: tumor surface incision with STAR + NIRF (Saeidi / Ge et al. 2019, porcine tongue) was the starting point of the JHU [[Autonomous Tumor Resection|autonomous tumor resection]] line; in 2026 [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] advanced it to complete resection including deep dissection (negative margins in all 8 cases), with hardware that is no longer STAR but a UR10e electrocautery arm + a UR5 vacuum suction cup

## Related

- [[dVRK (da Vinci Research Kit)]] — the mainstream open-source platform in the same field, often compared side by side with STAR
- [[ORBIT-Surgical]] — benchmark that includes STAR tasks
- [[Deformable Object Dynamics]] — soft-tissue deformation modeling is STAR's core challenge
- [[Surgical Phase Recognition]] — a key perception subtask in the autonomous pipeline
- [[Levels of Autonomy (LASR)]] — STAR represents an L3+ autonomous surgery milestone
- [[Johns Hopkins University]]
- [[SRT-H]] — a subsequent autonomous surgical system from the same JHU (the STAR → SRT-H lineage), allowing direct comparison
- [[Full-Stack Robotics]]
- [[Cholecystectomy]]

## Appears in

- [[Lit Review - Autonomous Surgery Robotics]]
- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] — cited as one of the starting points of the autonomous tumor resection lineage (surface incision on porcine tongue with STAR + NIRF, 2019); AROPN advances this line to complete resection, but the platform has changed to dual UR arms + a vacuum suction cup
- [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]] — grades each of the two STAR generations (L2 / L2–3), and identifies "reducing unnecessary variation in technically standardized tasks" as the argument that the anastomosis experiments actually advance
- [[SRT-H (paper)]] — in the discussion, the authors compare with STAR anastomosis: no need for stents, fluorescent markers, or dedicated instruments, but STAR was in vivo whereas SRT-H was ex vivo
