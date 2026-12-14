---
type: concept
aliases:
  - Surgeon Ergonomics
  - Surgeon Human Factors
  - Surgeon Fatigue
domains: [Surgery Robotics]
tags: [ergonomics, surgeon, muscle-fatigue, my-research]
updated: 2026-12-05
sources: 3
---

**Surgeon Ergonomics (surgeon human factors / ergonomics of surgeons)**: the study of the musculoskeletal load, postural exposure, localized muscle fatigue and subjective discomfort that surgical work imposes on the surgeon, and of how the platform (open surgery / laparoscopy / robotic console) and the work environment change them. Common measurements fall into three categories: **postural exposure** (RULA, joint angles, skeleton estimation), **objective physiology** (%MVC and [[Joint Analysis of EMG Spectrum and Amplitude (JASA)|JASA]] from sEMG, electrodermal activity, ECG), and **subjective scales** (Borg CR-10, NASA-TLX, SUS). This is the problem domain of the user's COMFY / [[Discomfort Index Literature Review and Improvement Plan|Discomfort Index]] project.

## Why It Matters / Motivation

- **What problem it addresses**: minimally invasive surgery locks the surgeon into awkward postures with prolonged quasi-static exertion, and the incidence of musculoskeletal injury is high; robotic consoles are often promoted as "more comfortable", but objective evidence is limited, and the direction of the effect varies with muscle, task and experience.
- **What would happen without it**: platform comparisons would be left with only vendor claims and subjective questionnaires; questions such as "when should a microbreak be taken" and "which console is friendlier to the neck" would have no measurable criteria.

## Prerequisites

- Postural exposure assessment (RULA / joint angles) and sEMG basics → (this concept)
- Order: first understand "what is being measured" (what posture, muscle state and subjective perception can each tell you); only then can you see why the three types of metrics may point in different directions within the same study.

## Key Judgments (from ingested sources)

- **"Experienced" must be qualified by which kind of experience**: laparoscopy experts showed more localized fatigue than novices on [[Versius]] (Caballero 2025).
- **Console form factor is a variable**: Versius uses an open 3D console, whereas [[da Vinci]] uses an enclosed eyepiece design, so neck loads cannot be extrapolated from one to the other.
- **Lack of support shows up directly in workload metrics**: the NASA-TLX gap for the [[Sensory Glove-Based Surgical Robot User Interface]] is attributed to unsupported hands and the absence of armrests and a headrest.
- **Subjective discomfort and EMG-based determinations must be designed to be time-aligned**: in Dufaug 2020, the side with no reported complaint was also classified as significantly fatigued.

## vs.

- Difference from [[Surgical Skill Assessment]]: the latter evaluates the **quality** of the operation (for the patient), while this concept evaluates the **cost** of the operation (to the surgeon); the relationship between the two (whether fatigue degrades surgical quality) is listed as future work by Caballero 2025.

## Related

- [[Joint Analysis of EMG Spectrum and Amplitude (JASA)]] · [[Teleoperation]] · [[Surgical Skill Assessment]]

## Appears in

- [[Sensory Glove-Based Surgical Robot User Interface]] — lack of armrests and a headrest led to higher NASA-TLX scores

## Next

- Armijo et al. 2019 (*Surg Endosc*) — EMG comparison of LAP vs. robotic surgery across 28 real operations, closer to clinical practice than the two simulation studies
