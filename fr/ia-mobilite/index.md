---
layout: page
title: IA & Mobilité
lang: fr
ref: ia-mobilite
permalink: /fr/ia-mobilite/
---

Page hub du cours **IA & Mobilité** à l'ESTACA (5A Éco-mobilité) et des ateliers associés.

## 2026-2027 — TP OpenCode × SUMO (16 décembre 2026)

Séance pratique : installer **OpenCode Desktop**, connecter les modèles gratuits (OpenCode + OpenRouter), installer **SUMO** (1.28 ou 1.29), utiliser le réseau routier de référence du centre de **Laval** construit depuis OpenStreetMap, télécharger le **GTFS TUL** (toutes les lignes de bus dans les scénarios optionnels), explorer les données avec un script Python écrit par OpenCode, puis lancer une simulation vérifiable de la ligne A et apprendre à déboguer des cas d'échec.

- **Guide étudiant complet** : [TP OpenCode × SUMO — guide étudiant]({{ '/fr/ia-mobilite/tp-opencode/' | relative_url }})
- **Kit de départ (ZIP, ~1,6 Mo)** : [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }})
- **Supports de cours** (archive des diaporamas, mise à jour au fil des séances) : [télécharger l'archive]({{ '/assets/files/estaca-ia-mobilite/supports-de-cours.zip' | relative_url }})
- Téléchargements officiels : [OpenCode Desktop](https://opencode.ai/desktop) · [SUMO](https://sumo.dlr.de/docs/Downloads.html) · [GTFS TUL — Laval Agglomération](https://transport.data.gouv.fr/datasets/offre-de-transport-du-reseau-de-laval-agglomeration-gtfs)

**Contenu du kit** : `AGENTS.md` (règles : explications non-développeur, unités, vérifications), `data/attendus.md` (table des points de contrôle), réseau de référence + extrait OSM + arêtes du corridor + flux voitures de référence, guide GTFS, comptages réels de la Mayenne (`data/mayenne_trafic.csv`), test `hello/`, vérificateur v2 en lecture seule (`verifier.sh` / `verifier.ps1`, modes `entrees` / `sortie`), et `pannes/` (trois fichiers cassés pour l'exercice de débogage). Scénarios optionnels après le tronc commun : référence calibrée (compteurs Mayenne), Plan vélo 3 % → 10 %, fermeture D57 — tous construits avec OpenCode, même méthode.

Ni Docker ni Python pour le tronc commun : SUMO fonctionne avec de simples fichiers XML et des binaires natifs sous Windows et macOS. **Python est fortement recommandé** : c'est le langage natif de l'agent (règles en `.md` + scripts `.py`) et il débloque l'exploration des données, les graphiques, `randomTrips.py`, `gtfs2pt.py` et les vérifications automatiques — sans faire des étudiants des développeurs.

## Éditions précédentes

- **2025-2026** — atelier Vibe Coding (Mistral Vibe) : les pages de configuration et d'atelier de l'édition 2025 sont archivées ; les anciens liens redirigent vers cette page.
