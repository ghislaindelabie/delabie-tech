---
layout: page
title: "TP OpenCode × SUMO — AI & Mobility (Laval)"
lang: en
ref: ia-mobilite-tp-opencode
permalink: /ia-mobilite/tp-opencode/
---

*ESTACA 5A ECO · IA & Mobility module · 16 December 2026 · Ghislain Delabie*

**Goal.** Install and drive **OpenCode** (coding agent), install **SUMO**, use the **reference road network of central Laval** (built from OpenStreetMap), download **TUL GTFS**, explore the data with an OpenCode-written Python script, then build, run and **verify** a simulation of TUL line A — and learn to debug broken inputs.

> **Starter kit (ZIP)**: [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }}) — **Course materials**: [download the archive]({{ '/assets/files/estaca-ia-mobilite/supports-de-cours.zip' | relative_url }}) (updated after each session).
> The full detailed handout is in French: **[Guide étudiant complet]({{ '/fr/ia-mobilite/tp-opencode/' | relative_url }})**. **Checkpoints**: `data/attendus.md` in the kit (compare after every step: OK or ÉCART).

## Method: you drive the agent, you are not here to learn coding

This is not a programming course: you do not need to become a developer. At every step, **ask OpenCode to explain** what it does and what the words mean ("explain in 3 simple sentences what this command does", "why this option?", "what is a flow, a vType, a seed, a teleport?", "where does this number come from?"). The course-materials archive (unzip it into `docs/` → `docs/supports-de-cours/`) covers mobility models and concepts and is the reference for both you and the agent; if the folder is missing or empty, the agent simply says so and continues.

## 0. Two apps, no Python required for the core track, no Docker

| | Windows | macOS |
|---|---|---|
| **OpenCode Desktop** | `opencode-desktop-win-x64.exe` from https://opencode.ai/desktop | `.dmg` (Apple Silicon or Intel) from https://opencode.ai/desktop |
| **SUMO** | portable ZIP `sumo-win64-1.29.0.zip` (177 MB) from https://sumo.dlr.de/docs/Downloads.html → unzip to `C:\sumo` | official `sumo-1.28.0.pkg` from the same page → double-click installer (admin password); binaries in `/Library/Frameworks/EclipseSUMO.framework/Versions/1.28.0/EclipseSUMO/bin/` |

Windows: if `sumo --version` is not recognised, use the full path `C:\sumo\bin\sumo.exe` (same for `netconvert.exe`, `duarouter.exe`). macOS: `brew tap dlr-ts/sumo && brew install sumo` can fail on Homebrew 7 (`cxxstdlib_check`) — use the official `.pkg` instead; add the `bin` folder to PATH or use the full path. `sumo-gui` needs XQuartz, but the TP is headless.

SUMO is a microscopic traffic simulator: each vehicle is simulated second by second. Everything is XML files + CLI binaries: `duarouter` (trips → routes), `sumo` (run), `*.sumocfg` (config), outputs `summary.xml` and `tripinfo.xml`. **Python is strongly recommended** (install it with OpenCode for the exploration step): the agent's native language — `.md` rules + `.py` scripts: GTFS analysis, charts, `randomTrips.py`, `gtfs2pt.py`, automated checks. You do not need to know how to code: the agent writes the code, you ask for a short explanation and verify.

## 1–2. OpenCode Desktop + OpenRouter, then test free models

1. Install OpenCode Desktop and open the unzipped `tp-opencode-starter` folder as your workspace. Built-in free models (`opencode/…-free`) work without an account; names change over time.
2. For more free models: create a free account at https://openrouter.ai (no card) → **Keys** → **Create API key** → in OpenCode type `/connect` (or Settings → Providers) → **OpenRouter** → paste the key. Never paste a key in a chat or a file. OpenRouter limits (≈ 50 requests/day without credit) should be rechecked the evening before.
3. `/models`: choose a free model. Test prompt: *"Read `README.md`. Create `build/essai-modele.md` with three lines: your model name, this machine's OS, and the command that prints the current folder. Show the command output."* Record results in `journal-ia.md`. Repeat with a second free model; if a model loops or fails to call tools, switch models with `/models`.
4. Free data policy: only public data (OSM, GTFS TUL); never passwords, keys, personal data or non-public school documents.

## 3–4. Basic manipulations, AGENTS.md, SUMO smoke test

OpenCode reads `AGENTS.md` automatically (rules: non-developer explanations, no Python until you install it, read-only `data/` and verifier, compare each step with `data/attendus.md`, sources for every number). Practise: read a file, create `build/notes.md`, inspect a diff, accept/refuse a permission request, start a fresh session with `/new`.

Check SUMO: `sumo --version` → `Eclipse SUMO sumo 1.29.0` (or 1.28.0). Smoke test from the kit root:

```text
cd hello
netconvert -n hello.nod.xml -e hello.edg.xml -o hello.net.xml
sumo -c hello.sumocfg --seed 42
cd ..
```

Expected in `hello/summary.xml`: 10 loaded, 10 inserted, 10 arrived, 0 running, 0 teleports.

## 5. Laval scenario: reference network, exploration, line A + 300 cars/h

1. **GTFS**: download the TUL (Laval Agglomération) GTFS in `data/gtfs/` following `data/gtfs.md`.
2. **Network**: create `build/` and **copy `data/laval.net.xml` to `build/laval.net.xml`** (validated reference network, 879 edges, all 42 corridor edges). Rebuilding from `data/laval.osm` with `netconvert` is an optional bonus only.
3. **GTFS checkpoints**: busiest line = A; Monday school-period service = `LAVAL_26-Lundi_PS-Lundi-20`; direction Bozées = `direction_id=1`; at stop Marteau 07:00–09:00: 9 passages (07:11, 07:25, 07:39, 07:51, 08:03, 08:17, 08:27, 08:39, 08:49), mean headway ≈ 12.25 min → modelling hypothesis: **one bus every 720 s**.
4. **Explore the data before simulating — ask OpenCode to write the code**: install Python with OpenCode (`.venv` + `pandas` + `matplotlib`), ask for a script in `exploration/` producing `exploration/statistiques.md` + three PNG charts (trips per route, line A passages at Marteau over time, map of `build/laval.net.xml` with the corridor in red). Checkpoints: 23 routes, 705 stops, 6,111 trips; line A busiest (1,179); 9 passages / 12.25 min; 42/42 corridor edges.
5. **Buses** `build/bus.rou.xml`: vType `bus` (`vClass="bus"`, `length="12"`, `maxSpeed="15"`, `accel="1.2"`, `decel="4.0"`, `sigma="0"`), route `lineA_corridor` using the 42 space-separated edges of `data/corridor-ligne-a.txt`, flow `busA` from 25200 to 28800 with `period="720"` (5 buses).
6. **Cars** `build/voitures.trips.xml` from `data/flux-voitures-reference.csv`: vType `car`, 5 flows `v1`…`v5`, begin 25200, end 28800, `period="60"` (300 cars/h); route with `duarouter -n build/laval.net.xml -r build/voitures.trips.xml -o build/voitures.rou.xml --no-warnings`.
7. **Config** `build/scenario.sumocfg`: net `laval.net.xml`, route-files `voitures.rou.xml,bus.rou.xml`, 25200→29400, outputs `tripinfo.xml` + `summary.xml`.
8. **Input check then run**: `bash verifier.sh entrees` (macOS) or `.\verifier.ps1 -Mode entrees` → **OK** (42 edges, 5 buses, 5 flows, end ≥ 29400). Then `sumo -c build/scenario.sumocfg --seed 42` (about 1 s).

Expected reference run: `loaded = inserted = ended = arrived = 305` (300 cars + 5 buses), `running = 0`, `collisions = 0`, `teleports = 0`, mean car duration ≈ 154 s (±5 %), mean bus duration = 420 s (constant).

## 6. Verify, debug, guardrails

- **Output verifier**: `bash verifier.sh sortie build/summary.xml build/tripinfo.xml 5` (macOS) or `.\verifier.ps1 -Mode sortie -Summary build\summary.xml -Tripinfo build\tripinfo.xml -ExpectedBuses 5` (Windows). Read-only: never edit them. Each FAIL gives a plain-language lead; the non-blocking `INFO` line compares the simulated bus (420 s) with the official GTFS schedule Marteau → Kellermann (540–720 s, mean ≈ 673 s): no stops are modelled, a limitation to discuss.
- Hand checks: 5 buses = 3600/720; 300 cars = 5 × 3600/60; total 305.
- **Debugging exercise (`pannes/`)**: three broken files, one problem each — `pannes/bus-periode-600.rou.xml`, `pannes/fin-trop-courte.sumocfg`, `pannes/demande-trop-forte.trips.xml`. For each: copy it over the matching file in `build/`, rerun `sumo` (and `duarouter` for the third), read the verifier FAIL + lead, find the cause, fix, rerun until OK. No fixes are given in the student kit. A run with teleports is **not valid**: stuck vehicles are a yield deadlock at a priority junction (OSM import artefact), not the real capacity of Laval.
- Reproducibility: same seed = same result; note the seed in `resultats.md` (another seed changes counts? no — counts stay valid, mean durations vary ≈1 %).

## 7. Optional scenarios after the core (same method) and Python going further

Once the core track is done, ask OpenCode to play a scenario, exactly the same way: it writes the calibration/closure code, you verify and compare. Data: `data/mayenne_trafic.csv` (real Mayenne counts, Licence Ouverte 2.0): D57 centre 26,793 veh/day, D31 near Laval 15,017 veh/day; explicit hypotheses (5 % morning peak, D57/D31 split 64.1 %/35.9 %, study scale 210 cars/h = κ 0.10 of the 2,090 veh/h estimated peak, bike modal share 3 % / 10 %, all TUL lines from GTFS = 59 buses 07:00–08:00).

- **A — calibrated reference**: 210 cars + 6 bikes + 59 buses → 275 arrived, 2 teleports (bus micro-jams); mean durations cars 258.7 s, bikes 588 s, bus 515.7 s.
- **B — Plan vélo 10 %**: 194 cars + 22 bikes + 59 buses → 16 trips/h shifted to bikes; car 259.3 s, bikes 574.6 s, bus 515.8 s (lightly loaded network: little effect on car time).
- **C — close Bd des Tisserands (D57) to cars** (buses/bikes allowed): 275 arrived; car mean 287.7 s (+29 s, +11 %), mean route 2,415 m (+149 m), bus unchanged 515.7 s.
- Also D (bus lane / frequency), E (city-centre pedestrianisation), F (your own). Keep it simple; no deep comparison in class.

Python going further (homework): `randomTrips.py` (bundled SUMO tools, no extra package), then `.venv` + `rtree` for `gtfs2pt.py` (all TUL lines with real stops and timetables). Ask the agent to explain each step in one sentence — you never have to write the code yourself.
