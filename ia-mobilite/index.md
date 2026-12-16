---
layout: page
title: AI & Mobility
lang: en
ref: ia-mobilite
permalink: /ia-mobilite/
redirect_from:
  - /ia-mobilite/guide-mistral-vibe/
  - /ia-mobilite/vibe-workshop/
---

Course hub for **AI & Mobility** at ESTACA (5th-year Éco-mobilité track) and the related workshops.

## 2026-2027 — TP OpenCode × SUMO (16 December 2026)

Hands-on session: install **OpenCode Desktop**, connect free models (OpenCode + OpenRouter), install **SUMO** (1.28 or 1.29), use the reference road network of central **Laval** built from OpenStreetMap, download **TUL GTFS** (all bus lines in the optional scenarios), explore the data with an OpenCode-written Python script, then run a verifiable simulation of line A and learn to debug failure cases.

- **Student guide (French, full handout)**: [TP OpenCode × SUMO — guide étudiant]({{ '/fr/ia-mobilite/tp-opencode/' | relative_url }})
- **Starter kit (ZIP, ~1.6 MB)**: [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }})
- **Course materials** (slides bundle, updated after each session): [download the archive]({{ '/assets/files/estaca-ia-mobilite/supports-de-cours.zip' | relative_url }})
- Official downloads: [OpenCode Desktop](https://opencode.ai/desktop) · [SUMO](https://sumo.dlr.de/docs/Downloads.html) · [TUL GTFS — Laval Agglomération](https://transport.data.gouv.fr/datasets/offre-de-transport-du-reseau-de-laval-agglomeration-gtfs)

**In the kit**: `AGENTS.md` rules (non-developer explanations, units, verification), `data/attendus.md` checkpoint table, reference network + OSM extract + corridor edges + reference car flows, GTFS guide, real Mayenne traffic counts (`data/mayenne_trafic.csv`), `hello/` smoke test, read-only verifier v2 (`verifier.sh` / `verifier.ps1`, modes `entrees` / `sortie`), and `pannes/` (three broken files for the debugging exercise). Optional scenarios after the core track: calibrated reference (Mayenne counts), Plan vélo 3 % → 10 %, D57 road closure — all generated with OpenCode, same method.

No Docker required; no Python needed for the core track (SUMO runs from XML files and native binaries on Windows and macOS). **Python is strongly recommended**: it is the agent's native language (`.md` rules + `.py` scripts) and unlocks data exploration, charts, `randomTrips.py`, `gtfs2pt.py` and automated checks — without turning students into developers.

## Earlier editions

- **2025-2026** — Vibe Coding workshop (Mistral Vibe): the 2025 setup guide and workshop pages are archived; the old links redirect to this hub.
