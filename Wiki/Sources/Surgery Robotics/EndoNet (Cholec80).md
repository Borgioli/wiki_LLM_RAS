---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_EndoNet - A Deep Architecture for Recognition Tasks on Laparoscopic Videos (Cholec80)]]"
authors: Andru P. Twinanda, Sherif Shehata, Didier Mutter, Jacques Marescaux, Michel de Mathelin, Nicolas Padoy
venue: IEEE Transactions on Medical Imaging (TMI) 2017 (arXiv:1602.03012, 2016)
date: 2016-05-23
tags: [surgical-dataset, cholec80, phase-recognition, tool-presence-detection, multi-task-learning, cnn, plwm-background]
updated: 2026-07-23
aliases: [EndoNet]
---
## TL;DR

A cornerstone work in surgical scene understanding that did two things. ① Built the **Cholec80** dataset: 80 laparoscopic cholecystectomy videos performed by 13 surgeons, 25→1 fps, with frame-by-frame annotation of **7 surgical phases + 7 surgical tools** and a 40+40 split (the fine-tuning subset has about 86K frames). It was an order of magnitude larger than previous datasets (<20 cases), became one of the commonly used benchmarks in phase recognition / [[Surgical Tool Detection|tool presence detection]], and is also the root of a whole data lineage including CholecT45/T50 and surgical video world models. ② Proposed **EndoNet**, an AlexNet-based multi-task CNN that performs phase and tool recognition simultaneously and concatenates the output of the tool head into the phase feature, explicitly injecting a tool prior; it is combined with an SVM + two-level HHMM for temporal smoothing. According to the authors, it is the first work to use CNNs for multiple recognition tasks on laparoscopic videos, and it established the classic paradigm of "fine-tuning a large model + multi-task + post-hoc temporal model".

## Key Contributions / Claims

- Released **Cholec80**: the "ImageNet moment" of surgical scene understanding, with dual frame-by-frame annotation of 7 phases + 7 tools, deployable on vision alone
- **EndoNet** multi-task CNN: one AlexNet backbone and two heads, with tool confidences concatenated into the phase feature (the automatically learned tool signal ≈ ground-truth)
- Demonstrated that the two-stage division of labor, "perception (frame-wise CNN) + temporal modeling (HHMM, Viterbi offline / forward online)", is effective for surgical workflow recognition
- Set up the engineering red line of "relying on the endoscopic image, not on external devices such as RFID", a prerequisite for the deployability that surgical world models / VLAs pursue

## Related Entries

- Entities: [[Cholec80]] · [[University of Strasbourg]] · [[IHU Strasbourg]] · [[Nicolas Padoy]]
- Concepts: [[Surgical Phase Recognition]] · [[Convolutional Neural Network]] · [[Surgical Action Triplet]] (downstream annotation extension) · [[CholecT50]]
- [[Cholecystectomy]]

## Related sources

- [[CholecT50 (Data Splits and Metrics)]] -- a direct extension on the same batch of surgical recordings, with annotations refined from phase/tool to ⟨instrument, verb, target⟩ triplets
- [[SurgFUTR]] · [[Cosmos-H-Surgical]] (one of the data origins for later surgical perception / world model work)
- [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] (surgery-specific datasets / foundation layer)
- [[Swin-TTE YOLO-Guided Phase Recognition (Cholec80)|Swin-TTE]]: Swin + temporal Transformer phase recognition on Cholec80 in 2026; it miscites the dataset as [40] and uses only 61–80 as the test set

> See the original text for details.
> Frozen (codex review + PDF verification, 2026-07-23).
