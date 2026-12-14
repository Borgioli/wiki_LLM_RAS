---
type: entity
category: dataset
aliases:
  - Open-H
  - Open-H Embodiment
  - PhysicalAI-Robotics-Open-H-Embodiment
  - Open-H Multi-Embodiment Surgical Benchmark
domains:
  - Surgery Robotics
tags:
  - dataset
  - benchmark
  - surgical-robotics
  - multi-embodiment
  - nvidia
updated: 2026-10-16
sources: 8
---

Open-H-Embodiment is a **community-built multi-embodiment surgical dataset/benchmark** released by [[NVIDIA]] (HF: `nvidia/PhysicalAI-Robotics-Open-H-Embodiment`), and is the training foundation for the released [[Cosmos-H-Surgical]] model and [[Cosmos-H-Dreams]]. It can be likened to [[Open X-Embodiment]] for the surgical domain.

## Key facts

- **Scale**: about **26,500+ surgical task demonstrations** (plus CMR Versius clinical procedure data), spanning **32 datasets · 9 robot embodiments · 10+ institutions**, totaling about **4.9 million frames of synchronized video-kinematics data**.
- **Split**: about 95% training+validation / 5% test.
- **Coverage**: clinical procedures on CMR Surgical [[Versius]] (cholecystectomy, prostatectomy, inguinal hernia, hysterectomy) + [[dVRK (da Vinci Research Kit)|dVRK]] + platforms such as MITIC; tasks include suturing, tissue manipulation and peg transfer.
- **Unified action representation**: a **44-dimensional** action vector (**22 dimensions per arm**) encoding end-effector pose and gripper commands, **unified across the 9 embodiments**. This is the core design that makes it a "multi-embodiment" benchmark.
- ⭐ **The kinematic actions for Versius are "hybrid relative actions", and the model card directly cites [[Surgical Robot Transformer (SRT)]] (arXiv 2407.12998) as the source of the definition** — that is, SRT's relative action formulation is the **documented basis** of this Cosmos surgical line, not merely a similar idea.

## Actual repository structure (HF API tree pulled on 2026-07-28)

The top level is divided into **three major categories**, with directories under them organized by institution and then by dataset. Measured: **76 leaf datasets / 26 institutions**:

**Endoscopy (3)** — `cuhk/openh_dataset_full` · `jhu/imerse` · `ut_austin/arts_lab`

**Surgical (56 / 18 institutions)**
| Institution | Datasets |
|---|---|
| cmr_surgical | cholecystectomy · dry_box · hysterectomy · inguinal_hernia · peg_transfer · prostatectomy |
| hamlyn | knot_tying · needle_grasp_and_handover · peg_transfer · suturing_1/2 · tissue_lifting · tissue_retraction |
| obuda | frs_dome_1 · needlethreading_1/2 · pegtransfer_1/2 · pork_1 · rollercoaster_1 · seaspike_1/2/3 · skinphantom_1 |
| ubc | gauzecutting · knottying · needlepassing · pegtransfering · pickandplace · suturing · wirechasing · wirechasing3d (all _merged) |
| **ucsd** | surgical_learning_dataset · dataset2 · retraction_dataset3 · **retraction_failurecase** |
| utenn | benchtop_datasets_round2_with_part_seg · surgical_video_datasets (+round2_with_part_seg / with_tip_pose) |
| turin | mitic_lerobot_ex_vivo · plastic_pad · plastic_pad_3dmed · plastic_tube |
| **jhu** | imerse · lcsr |
| **uic** | uic_crcd_lerobot |
| ucberkeley | debridement_lerobot |
| Other single-dataset institutions | moon_surgical · polyu · rob_surgical · sanoscience · semaphor · stanford · tud · virtual_incision |

**Ultrasound (17 / 5 institutions)** — balgrist (sonogym_open_h_us_guidance_l1–l5 + 6 of the ultrabones series, including synthetic_robot variants) · cuhk (bernard_cheng · hongliang_ren · xiangyu_chu) · hkbu/ultravision_lab · imfusion · tum/camp_lab

### 💡 Correspondence with the labs this vault follows (bidirectional cross-references established)

The four lab folders already in the raw layer **all happen to be Open-H contributing institutions**:

| Vault raw folder | Open-H path | Correspondence | Strength of evidence |
|---|---|---|---|
| `05_UIC/` | `Surgical/uic/uic_crcd_lerobot` | The LeRobot-converted version of [[CRCD Dataset]] ([[Milos Zefran]]'s group) | ✅ Both name and institution match; the vault holds the two original papers, CRCD and Expanded CRCD |
| `07_UCSD_ARCLab/` | 4 under `Surgical/ucsd/` | surgical_learning ×2 · retraction ×1 · **retraction_failurecase** ×1 ([[Michael Yip]] / ARCLab) | Inferred from the institution directory |
| `06_UC Berkeley_AUTOLAB/` | `Surgical/ucberkeley/debridement_lerobot` | Surgical debridement, a classic dVRK task line of [[Ken Goldberg]] / AUTOLAB | Inferred from the institution directory + task name |
| `04_JHU/` | `Surgical/jhu/{imerse, lcsr}` + `Endoscopy/jhu/imerse` | LCSR = Laboratory for Computational Sensing and Robotics; **the only contributing institution spanning two major categories** | ✅ The directory name is the lab name |

**Fifth group (no corresponding raw folder; page added on 2026-07-28)**: 7 under `Surgical/hamlyn/` → [[Hamlyn Centre]] ([[Imperial College London]]). suturing_1/2 · knot_tying · needle_grasp_and_handover · peg_transfer · tissue_lifting · tissue_retraction.

> ⭐⭐ **Cross-institution pairing on the same task is the most underrated value of this data**: Hamlyn's `needle_grasp_and_handover` / `knot_tying` / `suturing` **correspond directly in task vocabulary** to the four [[Cosmos-Surg-dVRK]] tabletop tasks (needle pickup / handover / throw / knot tying) and to the [[Cosmos-H-Surgical]] paper's tasks (needle pickup & hand-over); `tissue_retraction` in turn corresponds to UCSD's retraction series. Pairings with **the same task, different institutions and different collection environments** are extremely scarce in the surgical domain, and are ideal as an OOD test set for checking whether a world model trained on data from a single institution can generalize across collection environments.

> ⭐ `ucsd/surgical_learning_retraction_failurecase` is an explicit **failure-case** dataset — a rare concrete realization on the data side of what the [[Cosmos-Surg-dVRK]] ablation argued: "the training data of a world model used for evaluation must contain failures". It is a ready-made source of negative samples when running experiments in this direction.

## Format and license

- **LeRobot v2.1** format: one MP4 per episode, kinematics stored in Parquet, and a JSON/JSONL manifest linking each Parquet row to the corresponding video.
- **CC-BY-4.0** (for the dataset itself; note that this differs from the model's NVIDIA Open Model License).
- Created in **2026-02**; governed by the Open-H-Embodiment community and Steering Group, hosted by NVIDIA.
- Both the collection and annotation methods are **hybrid** (manual / automated sensing / synthetic).
- **33** contributing institutions (listed on the card, more than the 26 in the current tree): Balgrist · CMR · CUHK · GBU(China) · HKBU · Hamlyn · ImFusion · JHU · Leeds · MBZUAI(UAE) · Moon Surgical · NVIDIA · Northwell · Obuda · PolyU(HK) · Qilu Hospital of Shandong University · Rob Surgical · Sanoscience · SDSC · Semaphor · Stanford · TUD · TUM · Tuodao · Turin · UBC · UCB · UCSD · UIC · UTenn · UTexas · Vanderbilt · Virtual Incision.
- Data collection toolchain: `github.com/open-h-embodiment/data-collection`

> ⚠️ **There are two sets of scale figures; do not mix them**:
> - **Dataset card (current full set)**: **750 hours**, **120,000** paired video-kinematics trajectories, 4.5 TB.
> - **Model card (snapshot at the time [[Cosmos-H-Surgical]] was trained)**: ~26,500+ demonstrations, **32 datasets**, 9 embodiments, ~4.9 million frames.
>
> The difference is large. The most likely explanation is that **the community dataset keeps growing**: the model card describes the subset as of its training time (~2026-03), whereas the current tree already has 76 leaf datasets. **When citing the scale, you must state whether it is the "training snapshot" or the "current full set".**
>
> ✅ Incidental conclusion: **SATA does not appear at any level of the current tree** (neither the dataset card nor the model card mentions SATA either). So for the earlier question of "whether SATA is one of those 32", the existing evidence **leans toward no** (at least it does not exist under that name). For the distinction from [[SATA Dataset]], see its page.

## Related

- [[NVIDIA]]
- [[Cosmos-H-Surgical]] · [[Cosmos-H-Dreams]]
- [[Surgical Robot Transformer (SRT)]] — source of the action representation's definition
- [[dVRK (da Vinci Research Kit)]] · [[Versius]]
- [[Open X-Embodiment]] — the counterpart in general robotics
- [[SATA Dataset]] — ⚠️ a different dataset, see below

> ⚠️ **Relationship to [[SATA Dataset]] (this wiki once mistakenly treated them as referring to the same thing)**: SATA is the set of 2,447 expert-annotated video clips curated in the [[Cosmos-H-Surgical]] **paper**; Open-H is the larger-scope community benchmark used to train the **released model**. The two are **two artifacts of different scope** from the same project line, not two names for the same dataset.
> **Checked (2026-07-28)**: SATA does not appear at any level of Open-H's current repository tree, and neither the dataset card nor the model card mentions it — the existing evidence leans toward "SATA is not included in it"; see the repository structure section below for details.

## Appears in

- [[Cosmos-H-Surgical]] — the released Cosmos-H-Surgical-Simulator is fine-tuned on this dataset
- [[Cosmos-H-Dreams]] — the teacher model's multi-embodiment surgical prior comes from this dataset
- [[Cosmos-Surg-dVRK]] (for contrast) — that work did **not** use Open-H, but its own tabletop suture pad (3,036 clips) and porcine cholecystectomy (16,506 clips) datasets
- [[SurgCast]] — the paper lists it as a source of "paired video + kinematics" data on the surgical side (ref [17])
