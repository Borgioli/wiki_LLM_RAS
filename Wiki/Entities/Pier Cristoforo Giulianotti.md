---
type: entity
category: person
aliases: [Giulianotti, Pier C. Giulianotti, Pier Cristoforo Giulianotti]
domains: [Surgery Robotics]
tags: [person, surgeon, autonomous-surgery, clinical, haptics]
updated: 2026-09-01
sources: 6
---
**Pier Cristoforo Giulianotti** is a robotic surgeon at UIC, the **clinical collaborator** on [[Kihwan Oh]]'s doctoral work and a member of the defense committee. His role in this vault is not to provide methods but to provide **criteria**: from a surgeon's perspective, pointing out where the truly hard problems of autonomous surgery lie, and which engineering directions are wasted effort.

## Key Facts

- **Position**: Clinical collaborator on Kihwan Oh's dissertation *Toward Autonomous Robot-Assisted Surgery*; the defense committee consisted of Žefran (chair, i.e. [[Milos Zefran]]), Giulianotti, Hanessian, Chetting, and Leo Chen (external member from WPI). All the work revolves around [[Cholecystectomy|cholecystectomy]] carried out on the [[dVRK (da Vinci Research Kit)]].
- **Stance on haptic feedback: explicitly opposed**. Three reasons: (1) he says he has operated without haptics for more than 20 years and has **built up a tactile "impression" in his brain**, which he calls "an old, outdated sensation"; (2) instruments with haptics cost about 10× as much ($15k vs $1.5k) and cannot be sterilized for reuse, adding cost without a clear therapeutic benefit; (3) companies push it more out of economic pressure and a motive to **lock in proprietary consumables**.
- **The alternative direction he proposes**: build new kinds of sensing that do what surgeons **cannot** do, such as intraoperative cancer lesion detection and perfusion sensing, rather than imitating touch.
- **Judgment on autonomy: the truly hard problem is identifying the dissection plane**. The core of cholecystectomy is not trajectory accuracy but judging the correct dissection plane, which is defined by a mixture of **color × shape × tension × fluid content**; the surgeon fuses these modalities in their head.
- **Judgment on pure imitation**: imitating a trillion frames can reproduce the motions but **without understanding**; tissue differs enormously between patients (normal, soft, fluid-containing organs vs diseased, thickened, stiff ones), so pure imitation will not generalize. He argues that the real innovation is teaching the model "**what** a gallbladder **is**" and "**why** the surgeon chooses this plane rather than another". His exact words were "We should approach the problem philosophically."
- **The structure of the disagreement he triggered at the defense**: Žefran countered that "surgeons can make the judgment from images alone", which shows that the signal is indeed in the video and simply has not been extracted, pointing to a video backbone + Vision-Action-Language model; Hanessian / Chetting instead staked the way forward on **video [[World Model|world models]]** (action-conditioned next-frame prediction in latent space, implicitly learning geometry and deformation). Their shared reservation was that surgical data is several orders of magnitude smaller than internet text, and whether emergent abilities will appear is unknown.

## Related

- [[Kihwan Oh]] · [[Milos Zefran]] · [[CRCD Dataset]] — the UIC research line he belongs to
- [[Cholecystectomy]] · [[dVRK (da Vinci Research Kit)]] · [[da Vinci]] · [[Intuitive Surgical]]
- [[Tactile Sensing]] — the direction he explicitly opposes
- [[Imitation Learning]] · [[World Model]] · [[Levels of Autonomy (LASR)]] · [[Surgical Foundation Models]]
- [[University of Illinois Chicago (UIC)]]

## Appears in

- [[Kihwan Defence (Source Card)]] — source of the two debates on haptics and on "what counts as the right kind of intelligence"
- [[Autonomous Dissection in Robotic Cholecystectomy]] — clinical collaborator; the clinical rationale for the future direction of prioritizing hook-and-pull over direct cauterization (reducing the risk of postcholecystectomy syndrome) comes from the conclusion of this paper
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — clinical collaborator; the data were collected by his surgical team at UIC under a standardized technique
- [[Sensory Glove-Based Surgical Robot User Interface]] — clinical collaborator; the 5 surgeon participants in the user study came from his team
- [[Expanded CRCD]] — clinical-side PI; the surgeon profile layer newly added in this expanded version was provided by his team
