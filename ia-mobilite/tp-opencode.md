---
layout: page
title: "TP OpenCode × SUMO — AI & Mobility (Laval)"
lang: en
ref: ia-mobilite-tp-opencode
permalink: /ia-mobilite/tp-opencode/
---

*ESTACA 5A ECO · IA & Mobility module · 16 December 2026 · Ghislain Delabie*

**Goal.** Install and drive **OpenCode** (coding agent), install **SUMO** (traffic simulator), build a road network of central **Laval** from OpenStreetMap, inject **TUL bus line A** (official GTFS timetable) and a synthetic car demand, run the simulation and **verify** the results.

> The full detailed handout is in French: **[Guide étudiant complet]({{ '/fr/ia-mobilite/tp-opencode/' | relative_url }})**.
> **Starter kit (ZIP)**: [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }}) (1.5 MB, including the course deck `docs/support-de-cours.pdf`).

## Method: you drive the agent, you are not here to learn coding

This is not a programming course: you do not need to become a developer. At every step, **ask OpenCode to explain** what it does and what the words mean ("explain in 3 simple sentences what this command does", "why this option?", "what is a flow, a vType, a seed, a teleport?", "where does this number come from?"). The course deck in the kit (`docs/support-de-cours.pdf`) covers mobility models and concepts and is the reference for both you and the agent.

## 0. Two apps, no Python, no Docker

| | Windows | macOS |
|---|---|---|
| **OpenCode Desktop** | `opencode-desktop-win-x64.exe` from https://opencode.ai/desktop | `.dmg` (Apple Silicon or Intel) from https://opencode.ai/desktop |
| **SUMO** | portable ZIP `sumo-win64-1.29.0.zip` (177 MB) from https://sumo.dlr.de/docs/Downloads.html → unzip to `C:\sumo` | official `sumo-1.28.0.pkg` from the same page → double-click installer (admin password); binaries in `/Library/Frameworks/EclipseSUMO.framework/Versions/1.28.0/EclipseSUMO/bin/` |

Windows: if `sumo --version` is not recognised, use the full path `C:\sumo\bin\sumo.exe` (same for `netconvert.exe`, `duarouter.exe`). macOS: `brew tap dlr-ts/sumo && brew install sumo` can fail on Homebrew 7 (obsolete formula, `cxxstdlib_check`) — use the official `.pkg` instead; add the `bin` folder to PATH or use the full path. `sumo-gui` needs XQuartz, but the TP is headless (`sumo` command line).

SUMO is a microscopic traffic simulator: each vehicle is simulated second by second. Everything is XML files + CLI binaries: `netconvert` (OSM → road network), `duarouter` (trips → routes), `sumo` (run), `*.sumocfg` (config), outputs `summary.xml` and `tripinfo.xml`. No Python is needed for the core track, but **installing Python is strongly recommended**: it unlocks the full power of OpenCode. Python is the agent's native language — `.md` rule files + `.py` scripts to act: GTFS processing, `randomTrips.py`, `gtfs2pt.py` (needs `pip install pandas rtree`), automated checks. You do not need to know how to code: the agent writes the code, you ask for a short explanation and verify.

## 1–2. OpenCode Desktop + OpenRouter, then test free models

1. Install OpenCode Desktop and open the unzipped `tp-opencode-starter` folder as your workspace. Built-in free models (`opencode/…-free`) work without an account.
2. For more free models: create a free account at https://openrouter.ai (no card) → **Keys** → **Create API key** → in OpenCode type `/connect` (or Settings → Providers) → **OpenRouter** → paste the key. Never paste a key in a chat or a file.
3. `/models`: choose a free model. Test prompt: *"Read `README.md`. Create `build/essai-modele.md` with three lines: your model name, this machine's OS, and the command that prints the current folder. Show the command output."* Record results in `journal-ia.md`. Repeat with a second free model; if a model loops or fails to call tools, switch models with `/models`.
4. Free data policy: only public data (OSM, GTFS TUL); never passwords, keys, personal data or non-public school documents.

## 3–4. Basic manipulations, AGENTS.md, SUMO smoke test

OpenCode reads `AGENTS.md` automatically (rules: no Python by default, units, read-only `data/` and verifier, sources for every number). Practise: read a file, create `build/notes.md`, inspect a diff, accept/refuse a permission request, start a fresh session with `/new`.

Check SUMO: `sumo --version` → `Eclipse SUMO sumo 1.29.0` (or 1.28.0). Smoke test from the kit root:

```text
cd hello
netconvert -n hello.nod.xml -e hello.edg.xml -o hello.net.xml
sumo -c hello.sumocfg --seed 42
cd ..
```

Expected in `hello/summary.xml`: 10 loaded, 10 inserted, 10 arrived, 0 running, 0 teleports.

## 5. Laval scenario: TUL line A + 300 cars/h

1. **GTFS**: download the TUL (Laval Agglomération) GTFS in `data/gtfs/` following `data/gtfs.md`.
2. **GTFS analysis (no Python; PowerShell on Windows, zsh/awk on macOS)**: busiest line = A; Monday school-period service = `LAVAL_26-Lundi_PS-Lundi-20`; direction Bozées = `direction_id=1`; at stop Marteau between 07:00 and 09:00: 9 passages (07:11, 07:25, 07:39, 07:51, 08:03, 08:17, 08:27, 08:39, 08:49), mean headway ≈ 12.25 min → modelling hypothesis: **one bus every 720 s**.
3. **Network** (from `data/laval.osm`):
   `netconvert --osm-files data/laval.osm -o build/laval.net.xml --geometry.remove --roundabouts.guess --ramps.guess --junctions.join --tls.guess --tls.guess-signals --tls.discard-simple --no-turnarounds --remove-edges.isolated --keep-edges.by-vclass passenger,bus --no-warnings`
   (fallback: copy `data/laval.net.xml` to `build/laval.net.xml`). Expected: ~880 normal edges (879 on SUMO 1.29, 885 on 1.28; same corridor edge IDs).
4. **Explore the data before simulating — ask OpenCode to write the code** (the Python moment): install Python with OpenCode if needed (`.venv` + `pandas` + `matplotlib`, §7 below), then ask it to write a script in `exploration/` producing `exploration/statistiques.md` + three PNG charts: trips per route, line A passages at Marteau over time, and a map of `build/laval.net.xml` with the line A corridor in red. Expected checkpoints: 23 routes, 705 stops, 6,111 trips; line A busiest (1,179 trips); 9 passages at Marteau, mean interval 12.25 min; 42/42 corridor edges on the map.
5. **Buses** `build/bus.rou.xml`: vType `bus` (`vClass="bus"`, `length="12"`, `maxSpeed="15"`, `accel="1.2"`, `decel="4.0"`, `sigma="0"`), route `lineA_corridor` using the 42 space-separated edges of `data/corridor-ligne-a.txt`, flow `busA` from 25200 to 28800 with `period="720"`.
6. **Cars** `build/voitures.trips.xml` from `data/flux-voitures-reference.csv`: vType `car`, 5 flows `v1`…`v5`, begin 25200, end 28800, `period="60"` (300 cars/h); route with `duarouter -n build/laval.net.xml -r build/voitures.trips.xml -o build/voitures.rou.xml --no-warnings`.
7. **Config** `build/scenario.sumocfg`: net `laval.net.xml`, route-files `voitures.rou.xml,bus.rou.xml`, 25200→29400, outputs `tripinfo.xml` + `summary.xml`. Run: `sumo -c build/scenario.sumocfg --seed 42` (about 1 s).

Expected reference run: `loaded = inserted = ended = arrived = 305` (300 cars + 5 buses), `running = 0`, `teleports = 0`, mean car duration ≈ 154 s, mean bus duration ≈ 420 s.

## 6. Verify, iterate, guardrails

- Verifier: `bash verifier.sh build/summary.xml build/tripinfo.xml 5` (macOS) or `.\verifier.ps1 -Summary build\summary.xml -Tripinfo build\tripinfo.xml -ExpectedBuses 5` (Windows). Both are read-only: never edit them.
- Hand checks: 5 buses = 3600/720; 300 cars = 5 × 3600/60; total 305.
- Stress test: change car `period` from 60 to 40 s (450 cars/h), rerun `duarouter` and `sumo`: the verifier fails (79 running, 44 teleports on SUMO 1.28; 75/40 on 1.29). A run with teleports is **not valid** — explain why and keep the reference run.
- Run the reference again with `--seed 123`: counts stay valid, durations vary slightly. Record sources, hypotheses, commands, outputs in `resultats.md`.

## 7. Python — strongly recommended (not a coding course)

The core track works without Python, but install it with OpenCode (ideally for the step 4 exploration): ask it to install Python, verify the version, create a `.venv` and install `pandas` + `matplotlib`; OpenCode writes the exploration script and its three charts. Then try `randomTrips.py` (bundled SUMO tools), and optionally `rtree` for `gtfs2pt.py`. Ask the agent to explain each step in one sentence — you never have to write the code yourself.
