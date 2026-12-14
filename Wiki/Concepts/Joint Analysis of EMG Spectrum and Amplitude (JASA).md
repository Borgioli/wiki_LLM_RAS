---
type: concept
aliases:
  - JASA
  - Joint Analysis of EMG Spectrum and Amplitude
  - Joint EMG Spectrum-Amplitude Analysis
  - Combined EMG Spectrum and Amplitude Analysis
domains: [Surgery Robotics]
tags: [surface-emg, muscle-fatigue, ergonomics]
updated: 2026-12-05
sources: 2
---

**JASA (Joint Analysis of EMG Spectrum and Amplitude)**: for a segment of surface EMG (sEMG), separately regress amplitude (RMS / EA, usually normalized to %MVC) against time and a spectral statistic (median frequency MDF or mean frequency) against time, plot the two slopes as a single point on a two-dimensional plane, and judge the muscle state by quadrant: amplitude↑ + frequency↓ = **fatigue**; amplitude↓ + frequency↑ = **recovery**; both rising = **increased force**; both falling = **decreased force**. It was proposed by Luttmann, Jäger and colleagues in occupational ergonomics research in the 1990s (Luttmann 1996 is precisely a study of intraoperative muscle fatigue in urologists).

## Why it matters / Motivation

- **What problem it solves**: a downward spectral shift is the classic sEMG indicator of fatigue, but changes in force level by themselves also alter the spectrum and amplitude. Looking only at a falling MDF, one cannot distinguish "the muscle is fatiguing" from "less force was simply being exerted during this segment" (both lie in the lower half-plane). JASA uses the amplitude slope to separate these two cases.
- **What happens if it disappears**: EMG-based fatigue assessment under field conditions (as opposed to laboratory isometric contractions) would fall back to a single indicator, and conclusions in [[Surgeon Ergonomics|surgeon ergonomics]] research such as "is RAS less effortful / less fatiguing" could only rest on how high or low %MVC is. But %MVC reflects only activity level and cannot determine fatigue.

## Prerequisites

- Surface EMG RMS and %MVC normalization → power spectrum and the downward shift of median frequency with fatigue → significance testing of regression slopes → (this concept)
- The order cannot be reversed: the four quadrants of JASA are merely "sign combinations of two slopes". Without understanding why frequency drops during fatigue (conduction velocity declines), one will treat the quadrants as direct measurements rather than inferences.

## Variants / Lineage

- **Original JASA**: one point for the whole task, so the evolution of state is invisible.
- **Progressive method / sequential method** (Dufaug 2020): the window grows progressively from the start / a fixed-length window slides, producing a JASA sequence over time; the p values of both slopes are reported for each point and the worse one is taken, and a point counts as significant only if both axes are ≤ 0.1.
- **Fatigue vector** (Conforto 2014): taking the EA and mean frequency of the first isometric contraction as the baseline, the relative changes form the magnitude and phase of a two-dimensional vector.
- **RQA** (Keshavarz Panahi & Cho 2016): uses recurrence quantification analysis to identify intraoperative localized fatigue and its time of onset; this is a different line of work.

## vs.

- Compared with %MVC alone: %MVC is an **activity level**, whereas JASA is an inference of **state trend**; on the same data the two can lead to opposite conclusions (Caballero 2025: by %MVC, RAS is mostly lower; by JASA, experts are more fatigued on RAS).
- The "force" and "recovery" of JASA are both **inferred states**, not force measurements; neither of the two surgical studies has independent force measurements for validation.

## Known limitations

- Its validity under dynamic contractions has been questioned (González-Izal 2010 / 2012); it is better suited to quasi-static muscle groups such as the upper trapezius.
- The choice of window length, spectral statistic and significance threshold directly changes the conclusions, and these are often tuned on the same data. Validation on independent data is needed.

## Related

- [[Surgeon Ergonomics]]

## Appears in


## Next

- Hägg, Luttmann & Jäger 2000 (*J Electromyogr Kinesiol*) — the source of the 10 s EA / 5 s spectral window parameter set, and the most important paper to read before reproducing JASA
