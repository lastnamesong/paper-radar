# Paper Radar
> Research scout for wearable robotics, tactile dexterous manipulation and medical physical AI.

---

# Research Context — Wearables, Touch and Medicine

> **Agent usage**: This file is the *static, cross-cutting* **global anchor** — Identity, Purpose, the Pillars overview, and cross-pillar references. Per-pillar working context (Decision Log, Tracked Literature, Anti-topics) lives in `context/P0.md`, `context/P1.md` and `context/P2.md`. Read-only for the agent.

---

## 0. How to use this file [STABLE]

- This document is the **global anchor**: cross-cutting content that is not specific to one pillar.
- `context/P0.md`, `context/P1.md` and `context/P2.md` own their pillar's Decision Log, Tracked Literature and Anti-topics. Edit the pillar file for pillar content; edit this anchor only for cross-cutting content.
- Markers: `[STABLE]` changes rarely; `[LIVING]` is updated as research progresses; `[AGENT-INPUT]` is what the retrieval agent conditions on — keep it signal-dense.
- All formatting rules (emoji system, link format, Korean authoring principles) are in **`scouting/AUTHORING.md`**.

---

## 1. Identity [STABLE] [AGENT-INPUT]

> Research on **wearable robots, sensors and human biomechanics** (P0) on **tactile sensing and dexterous manipulation** (P1), and on **medical physical AI** (P2). All three are about the same thing: how a body, a hand or a medical robot senses contact and acts on it. A paper is relevant when it changes what a device senses through the body or through touch, how that signal is turned into assistance or manipulation, or how clinical skill is captured and carried out safely on a patient.

---

## 2. Purpose [STABLE]

Surface the few papers a day that bear on the open decisions in `context/P0.md`, `context/P1.md` and `context/P2.md`, scored against them, and turn the ones the maintainer names into Korean rewrites.

---

## 3. Long-term Context [STABLE → semi-LIVING]

The wearable side supplies the body signal and the assistance problem; the tactile side supplies the contact signal and the manipulation problem; the medical side supplies the setting where both must be safe. Where they meet — intent from the body, touch at the hand, a patient under the tool — is the long-term interest.

---

## 4. Pillars [STABLE structure, LIVING content] [AGENT-INPUT]

**Three pillars (P0–P2).** They are independent tracks sharing one scouting run.

Each pillar file owns its own scope, scouting lens, anti-topics, Decision Log and tracked literature. This table is the index — what a pillar owns in one line, how many decisions it holds, and where the rest of it lives. The ids themselves are mapped in `context/CLAUDE.md`.

| Pillar | Owns | Decisions | File |
|---|---|---|---|
| P0 — Wearable Robots, Sensors & Biomechanics | exoskeletons, wearable sensing, intent/gait estimation from worn devices, and the biomechanics they assist | 3 | `context/P0.md` |
| P1 — Tactile Sensing & Dexterous Manipulation | tactile sensors, VTLA policies, and dexterous and in-hand manipulation | 2 | `context/P1.md` |
| P2 — Medical Physical AI | learned ultrasound and surgical robots, clinical skill capture and datasets, and safe sensing and actuation for patient contact | 3 | `context/P2.md` |

Retired: none.

---

## 5. Venue Priority [AGENT-INPUT]

| Tier | Venues |
|------|--------|
| 1 | Science Robotics, Nature Machine Intelligence, CoRL, RSS |
| 2 | T-RO, TNSRE, ICRA, IROS |
| 3 | RA-L, T-MRB, IJCARS, Sensors/Soft Robotics and other peer-reviewed journals (archival weight) |
| 4 | arXiv raw (cs.RO, cs.LG, eess.SP) — noisiest, lowest default weight |

---

## 6. Cross-pollination Budget [AGENT-INPUT]

1 paper per pillar per slot from an adjacent field that plausibly transfers. A
slot is a 14-day block counted from Monday 2026-01-05, numbered
`n = ⌊days since 2026-01-05 ÷ 14⌋`; its field is A–D by `n mod 4` (A at 0), so
the four fields cycle in eight weeks. Rotating:
- **Slot A**: prosthetics and rehabilitation robotics (P0 adjacency)
- **Slot B**: VLA architecture advances broadly
- **Slot C**: flexible electronics and e-skin materials (P0 and P1 adjacency)
- **Slot D**: tactile sensing in neuroscience and haptics (P1 adjacency)

---

*End.*
