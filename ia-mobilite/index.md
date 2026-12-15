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

Hands-on session: install **OpenCode Desktop**, connect free models (OpenCode + OpenRouter), install **SUMO 1.29**, build a road network of central Laval from OpenStreetMap, inject **TUL bus line A** (GTFS) and a synthetic car demand, run the simulation and check it with a read-only verifier.

- **Student guide (French, full handout)**: [TP OpenCode × SUMO — guide étudiant]({{ '/fr/ia-mobilite/tp-opencode/' | relative_url }})
- **Starter kit (ZIP, 1.5 MB)**: [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }})
- Official downloads: [OpenCode Desktop](https://opencode.ai/desktop) · [SUMO](https://sumo.dlr.de/docs/Downloads.html) · [TUL GTFS — Laval Agglomération](https://transport.data.gouv.fr/datasets/offre-de-transport-du-reseau-de-laval-agglomeration-gtfs)

**In the kit**: `AGENTS.md` rules for the agent (no Python by default, units, verification), Laval OSM extract + fallback SUMO network, line A corridor edges, reference car flows, GTFS download guide, a `hello/` smoke test, and read-only verifiers (`verifier.sh` / `verifier.ps1`).

No Docker, and no Python needed to run the core track: SUMO runs from plain XML files and native binaries on Windows and macOS. **Python is strongly recommended** though: installed with OpenCode, it unlocks the agent's full power — `.md` rules + `.py` scripts, GTFS processing, `randomTrips.py`, `gtfs2pt.py`, automated checks — without turning students into developers.

## Earlier editions

- **2025-2026** — Vibe Coding workshop (Mistral Vibe): setup guide and workshop pages from the 2025 edition are archived; the old links redirect to this hub.
