---
type: source
domains: [Blog, Robotics]
source_path: "[[LeRobot Dataset Editor (acrosson)]]"
authors: Alexander (@acrosson)
venue: X/Twitter post + GitHub — github.com/acrosson/lerobot-dataset-editor
date: 2026-09-28
tags: [lerobot, demonstration-data, data-curation, vla, tooling, dataset-format]
updated: 2026-09-29
---
## TL;DR
One tweet + one small open-source tool, with a single-sentence thesis: **when fine-tuning a [[Vision-Language-Action Model (VLA)]] such as [[π₀ (pi-0)|π0.5]], the policy will faithfully learn the idle segments left in the demonstrations; "the robot not moving for a long time" itself becomes a cloned behavior**. To address this, the author wrote `lerobot-dataset-editor`, a locally run web UI for trimming the start and end of episodes in [[LeRobot]] v3.0 datasets, editing task descriptions, and deleting bad episodes. The tool itself is not complex; its value lies in the fact that it also documents **why the v3.0 dataset format turns "video editing" into repointing rather than re-encoding**.

## Key Contributions / Claims
- **Idling is a data-side failure mode of [[Behavior Cloning]], not an architecture problem**: BC replicates the *distribution* of the demonstrations, including near-zero-action frames. Teleoperators adjusting their posture, hesitating before a grasp, or waiting after finishing all contribute large numbers of idle frames, so the policy learns "output ≈ no motion" as a high-probability behavior, which shows up during rollout as getting stuck. **It is invisible on the loss curve** and can only be discovered through curation; see [[Demonstration Data Curation]].
- **In LeRobot v3.0, an episode is not a standalone file**, but a contiguous block of rows in a shared `data/**.parquet` + a `(from_timestamp, to_timestamp)` window in a shared `videos/**/*.mp4`. Therefore, trimming the first k frames = `from_timestamp += k/fps` and k fewer parquet rows: **no video is re-encoded and not a single byte of any mp4 is changed**, and the result can still be read by `LeRobotDataset` / `lerobot_train` / Rerun. Deleting an episode works the same way: its rows and metadata row disappear, the remaining episodes are renumbered 0..N-1, and the deleted video segment stays in the mp4 as unreferenced bytes (wasted disk space, not corruption).
- **Write discipline of staging + hard-link backup**: edits first go into `<dataset>/_editor/session.json` (keyed by episode index); before Save, `data/` and `meta/` are hard-linked into `_backups/<timestamp>/`. Because the writer replaces files by rename rather than truncating them, the hard links remain valid, a backup costs only a few MB, and rollback is a single `cp -R`.
- **The handling of statistics exposes a real trade-off**: Save recomputes `frame_index` / `timestamp` / global `index` / video windows / `meta/tasks.parquet` (and remaps `task_index`) / `meta/info.json` / the aggregate `meta/stats.json`; only the image statistics are carried over rather than recomputed, since the frames themselves have not changed and the effect of head trimming on the channel means is far smaller than lerobot's own sampling noise. The author reports that after trimming + deleting + editing tasks, the decoded frames are **pixel-for-pixel identical** to the original frames.
- **Usability details**: the source video is AV1 with multiple episodes per file (awkward for browsers on both counts), so ffmpeg is used to cut small H.264 clips + thumbnail filmstrips on demand. The cache key is a content hash of *(video file, offset, length)*, so the cache survives the renumbering caused by deletion. The `Σ|Δstate|` motion trace in the UI is the panel that **makes idle heads and tails visible at a glance**.
- **Limitations**: v3.0 only (does not read v2.x); trimming must be contiguous (you cannot cut out the middle or split an episode); trimmed bytes are not reclaimed (to reclaim them you have to rewrite a copy with LeRobot's own `dataset_tools.delete_episodes`); each episode keeps at least 2 frames.

## Involves
- Entities: [[LeRobot]] · [[Hugging Face]] · [[π₀ (pi-0)]] · [[Physical Intelligence]]
- Concepts: [[Demonstration Data Curation]] · [[Behavior Cloning]] · [[Imitation Learning]] · [[Teleoperation]] · [[Action Chunking]] · [[Vision-Language-Action Model (VLA)]]

## Related sources
- [[Awesome Agent Evals]] -- likewise a "tool/resource" clipping; its "if you can eval it, you have built it" and this card's "you can only delete the idle you can see" are the same observability claim, one on the evaluation side and the other on the data side
- [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] -- the model family being fine-tuned; that card covers how the policy learns, while this card covers how the demonstrations fed to it should first be cleaned

> For details, see the original: `source_path` (full tweet text + README highlights). This card only synthesizes and cross-references; it does not reproduce the full text.
