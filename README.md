<div align="center">

<a href="https://lastnamesong.github.io/paper-radar/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg"><img src="assets/hero.svg" width="880" alt="paper-radar — a literature radar for research, scouted twice a week and read in Korean."></picture></a>

**English** · [한국어](README.ko.md)

[![Reading site](https://img.shields.io/badge/reading_site-open-D97757?style=flat-square)](https://lastnamesong.github.io/paper-radar/)
[![Deploy site](https://img.shields.io/github/actions/workflow/status/lastnamesong/paper-radar/deploy-site.yml?branch=main&style=flat-square&label=deploy)](https://github.com/lastnamesong/paper-radar/actions/workflows/deploy-site.yml)
[![Scouting format](https://img.shields.io/github/actions/workflow/status/lastnamesong/paper-radar/check-scouting-format.yml?branch=main&style=flat-square&label=scouting%20format)](https://github.com/lastnamesong/paper-radar/actions/workflows/check-scouting-format.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-3D7DCA?style=flat-square)](LICENSE)
[![Built with Claude Code](https://img.shields.io/badge/built_with-Claude_Code-D97757?style=flat-square)](https://claude.com/claude-code)

![P0](https://img.shields.io/badge/P0-wearables_%26_biomechanics-2E8B7A?style=flat-square)
![P1](https://img.shields.io/badge/P1-tactile_%26_dexterous_manipulation-7A5CC2?style=flat-square)
![P2](https://img.shields.io/badge/P2-medical_physical_AI-C2785C?style=flat-square)
![Scouting](https://img.shields.io/badge/scouting-Wed_%26_Sat_07%3A00_KST-555?style=flat-square)
![Language](https://img.shields.io/badge/reports-한국어-555?style=flat-square)

</div>

<details open>
<summary><b>What this is</b> — a research tool for wearable robotics, tactile dexterous manipulation and medical physical AI</summary>
<br>

**paper-radar** is the literature radar for one research program: how a body,
a hand or a medical robot senses contact and acts on it. Every Wednesday and Saturday morning a scheduled
[Claude Code](https://claude.com/claude-code) routine sweeps arXiv and
Semantic Scholar — plus OpenAlex and PubMed for medicine — for the last two
weeks of papers, scores them against the
open decisions in `context/`, and commits one Korean report per research area. The
[reading site](https://lastnamesong.github.io/paper-radar/) publishes them.

| Research area | Covers |
|---|---|
| **P0** — Wearable Robots, Sensors & Biomechanics | Exoskeletons and exosuits, assistance control, wearable sensing (IMU, EMG, insole pressure, e-skin), intent and gait estimation, human biomechanics (joint kinetics, musculoskeletal modelling, metabolic cost) |
| **P1** — Tactile Sensing & Dexterous Manipulation | Vision-based, array and e-skin tactile sensors, vision-tactile-language-action (VTLA) policies, multi-fingered in-hand manipulation |
| **P2** — Medical Physical AI | Learned ultrasound and surgical robots, capture of clinical skill with handheld or worn devices and open datasets, safe and robust sensing and actuation for patient contact |

The reports land in `scouting/P0/`, `scouting/P1/` and `scouting/P2/`; the papers worth a full
read become rewrites in `analysis/`.

</details>

<details>
<summary><b>Why paper-radar</b> — from the arXiv flood to your next idea</summary>
<br>

| Without it | With paper-radar |
|---|---|
| Skim a hundred titles, remember none | **Scouting** — a few scored papers, tied to your open decisions |
| "I'll read it later" → never | **Analysis** — a Korean page you finish in a sitting |
| Three papers, the same claimed win | **Comparison** — only where they part |
| "Surely someone has tried this" | **Ideation** — the untried idea, and how to refute it |

Every rewrite starts from the arXiv original, not the abstract. Every judgement
is made against your own research areas and Decision Log. All of it publishes
together, in Korean, on the reading site.

</details>

<details>
<summary><b>How it works</b> — you own the context, the agent writes the rest</summary>
<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/own-dark.svg"><img src="assets/own.svg" width="880" alt="Who writes what: you write context/, and paper-radar reads it and writes scouting/, analysis/ and comparison/. Changes to context/ come to you as proposals."></picture>

`context/MASTER.md` holds what cuts across research areas, and each `context/P#.md`
holds one research area's decision log, tracked literature and anti-topics.

| Track | You run in [Claude Code](https://claude.com/claude-code) | It writes |
|:---:|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/track-scouting-dark.svg"><img src="assets/track-scouting.svg" height="64" alt="scouting"></picture><br><sub><b>Scouting</b></sub> | scheduled, every research area in one run — [setup](scouting/SETUP.md) · `/scout [areas]` | `scouting/P#/<date>.md` and `scouting/runs/<date>.md` — [format](scouting/AUTHORING.md) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/track-analysis-dark.svg"><img src="assets/track-analysis.svg" height="64" alt="analysis — one taxel under a lens"></picture><br><sub><b>Analysis</b></sub> | `/analyze <arXiv id>`, then `/proofread <id>` for looped passes against the original and its code | `analysis/<id>.md` — [format](analysis/AUTHORING.md) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/track-comparison-dark.svg"><img src="assets/track-comparison.svg" height="64" alt="comparison — two readings, one taxel apart"></picture><br><sub><b>Comparison</b></sub> | `/compare <id> <id> [<id>]` | `comparison/<slug>.md` — [format](comparison/AUTHORING.md) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="assets/track-ideation-dark.svg"><img src="assets/track-ideation.svg" height="64" alt="ideation"></picture><br><sub><b>Ideation</b></sub> | `/ideate [<id \| alias \| topic>]` | nothing in the repo — a chat answer, and a private page you answer on |

</details>

<details>
<summary><b>Ground rules</b> — what to know before you automate</summary>
<br>

- **Start by hand.** One report, reviewed ruthlessly, *then* the schedule.
- **You name the papers.** A report never feeds `analysis/` on its own.
- **No arXiv HTML, no rewrite.** Never written from the abstract.
- **The rewrite comes first.** `/compare` reads what `/analyze` wrote.

</details>

---

Derived from [jonghochoi/probe](https://github.com/jonghochoi/probe) (MIT License, Copyright (c) 2026 jonghochoi). Research areas, context and terminology are adapted to wearable robotics, biomechanics, tactile dexterous manipulation and medical physical AI.
Maintained by [Eunseok Song](https://www.linkedin.com/in/eunseok-song/).
