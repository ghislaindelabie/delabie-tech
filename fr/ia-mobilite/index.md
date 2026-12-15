---
layout: page
title: IA & Mobilité
lang: fr
ref: ia-mobilite
permalink: /fr/ia-mobilite/
---

Page hub du cours **IA & Mobilité** à l'ESTACA (5A Éco-mobilité) et des ateliers associés.

## 2026-2027 — TP OpenCode × SUMO (16 décembre 2026)

Séance pratique : installer **OpenCode Desktop**, connecter les modèles gratuits (OpenCode + OpenRouter), installer **SUMO 1.29**, construire un réseau routier du centre de Laval depuis OpenStreetMap, y injecter la **ligne A des TUL** (GTFS) et une demande automobile synthétique, lancer la simulation et la contrôler avec un vérificateur en lecture seule.

- **Guide étudiant complet** : [TP OpenCode × SUMO — guide étudiant]({{ '/fr/ia-mobilite/tp-opencode/' | relative_url }})
- **Kit de départ (ZIP, 1,5 Mo)** : [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }})
- Téléchargements officiels : [OpenCode Desktop](https://opencode.ai/desktop) · [SUMO](https://sumo.dlr.de/docs/Downloads.html) · [GTFS TUL — Laval Agglomération](https://transport.data.gouv.fr/datasets/offre-de-transport-du-reseau-de-laval-agglomeration-gtfs)

**Contenu du kit** : `AGENTS.md` (règles pour l'agent : pas de Python par défaut, unités, vérifications), extrait OSM de Laval + réseau SUMO de secours, arêtes du corridor de la ligne A, flux voitures de référence, guide de téléchargement GTFS, test `hello/`, et vérificateurs en lecture seule (`verifier.sh` / `verifier.ps1`).

Ni Docker ni Python pour le tronc commun : SUMO fonctionne avec de simples fichiers XML et des binaires natifs sous Windows et macOS. **Python est fortement recommandé** : installé avec OpenCode, il débloque toute la puissance de l'agent — règles en `.md` + scripts `.py`, traitement du GTFS, `randomTrips.py`, `gtfs2pt.py`, vérifications automatiques — sans faire des étudiants des développeurs.

## Éditions précédentes

- **2025-2026** — atelier Vibe Coding (Mistral Vibe) : les pages de configuration et d'atelier de l'édition 2025 sont archivées ; les anciens liens redirigent vers cette page.
