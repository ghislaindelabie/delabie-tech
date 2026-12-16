---
layout: page
title: "TP OpenCode × SUMO — guide étudiant (IA & Mobilité, ESTACA)"
lang: fr
ref: ia-mobilite-tp-opencode
permalink: /fr/ia-mobilite/tp-opencode/
---

# TP — OpenCode × SUMO : construire et vérifier un simulateur de trafic à Laval

*ESTACA 5A ECO · module IA & Mobilité · mercredi 16 décembre 2026 · Ghislain Delabie*

> **Kit de démarrage (ZIP, 1,5 Mo)** : [tp-opencode-starter.zip]({{ '/assets/files/estaca-ia-mobilite/tp-opencode-starter.zip' | relative_url }}) — **Supports de cours** : [télécharger l'archive]({{ '/assets/files/estaca-ia-mobilite/supports-de-cours.zip' | relative_url }}) (mise à jour au fil des séances)


**Objectif.** À la fin de l'après-midi, tu as installé et pris en main **OpenCode** (agent de code), installé **SUMO** (simulateur de trafic), construit un réseau de **Laval** à partir d'OpenStreetMap, injecté la **ligne A des TUL** (horaire GTFS officiel) et une demande automobile, lancé une simulation et **vérifié** que les résultats sont valables.

---

## La méthode : tu pilotes l'agent (tu n'es pas là pour apprendre à coder)

Ce TP **n'est pas un cours de programmation** : tu n'as pas besoin de devenir développeur. Tu es un futur ingénieur qui utilise un agent IA comme un assistant très rapide — et qui garde le contrôle.

**À chaque étape, demande à OpenCode de t'expliquer** ce qu'il fait et ce que ça veut dire. C'est comme ça que tu comprends l'outil, au lieu de seulement obtenir un résultat. Quelques questions à lui poser naturellement :
- « Explique-moi en 3 phrases simples ce que fait cette commande / ce fichier, sans jargon. »
- « Pourquoi as-tu choisi cette option ? Qu'est-ce qui se passerait sans elle ? »
- « Qu'est-ce qu'un flux, un `vType`, une graine (`--seed`), une téléportation, un temps de parcours ? »
- « D'où sort ce chiffre ? Montre-moi la commande et le fichier source. »
- « Je ne comprends pas cette erreur : explique-la simplement et propose une correction. »

Les **supports de cours** sont distribués dans une archive séparée : **Supports de cours : [télécharger l'archive](https://delabie.tech/fr/ia-mobilite/)** (mise à jour au fil des séances). Télécharge-la et décompresse-la dans `docs/` pour obtenir `docs/supports-de-cours/` : demande à l'agent de s'y référer et de te rappeler la notion correspondante quand il explique un résultat (simulation microscopique, flux, capacité, temps de parcours…). Si le dossier est absent ou vide, l'agent le signale simplement et continue.

**À chaque étape, compare avec `data/attendus.md`** (la table des points de contrôle) : demande à OpenCode « Compare avec `data/attendus.md` et dis-moi OK ou ÉCART ». En cas d'ÉCART, ne continue pas avant d'avoir trouvé la cause.

> **Règle d'or : l'agent propose, écrit et exécute ; toi tu vérifies.**
> Aucun chiffre ne va dans un rapport sans sa commande, sa source et un contrôle.

---

## 0. Ce qu'il faut télécharger et installer (2 logiciels, pas de Python)

| | Windows | macOS |
|---|---|---|
| **OpenCode Desktop** | `opencode-desktop-win-x64.exe` sur https://opencode.ai/desktop | `.dmg` (Apple Silicon ou Intel) sur https://opencode.ai/desktop |
| **SUMO** | ZIP portable `sumo-win64-1.29.0.zip` (177 Mo) depuis https://sumo.dlr.de/docs/Downloads.html → décompresser dans `C:\sumo` (pas besoin de droits admin) | Paquet officiel `sumo-1.28.0.pkg` depuis https://sumo.dlr.de/docs/Downloads.html → double-clic, mot de passe admin (testé OK). Binaires dans `/Library/Frameworks/EclipseSUMO.framework/Versions/1.28.0/EclipseSUMO/bin/` |
| **Kit de départ** | dossier `tp-opencode-starter` (ZIP) téléchargé depuis la page du cours, décompressé par exemple dans `Documents\tp-opencode-starter` | idem dans `~/Documents/tp-opencode-starter` |

- **Pas de Docker.** Python n'est pas nécessaire pour démarrer — mais **installe-le dès que tu peux** (§8) : c'est ce qui débloque la pleine puissance d'OpenCode.
- SUMO n'a pas besoin de Python pour fonctionner : `sumo`, `netconvert`, `duarouter` sont des programmes autonomes.
- **Windows** : si `sumo --version` n'est pas reconnu après avoir décompressé dans `C:\sumo`, utilise le chemin complet `C:\sumo\bin\sumo.exe` (ou ajoute `C:\sumo\bin` au PATH dans les paramètres système). Dis-le à OpenCode : il utilisera le bon chemin.
- **macOS** : `brew tap dlr-ts/sumo && brew install sumo` peut échouer sur Homebrew 7 (formule obsolète, erreur `cxxstdlib_check`) → **prends directement le `.pkg` officiel**. Le paquet n'ajoute pas `sumo` au PATH : ajoute `export PATH="/Library/Frameworks/EclipseSUMO.framework/Versions/1.28.0/EclipseSUMO/bin:$PATH"` à ton `~/.zshrc`, ou utilise le chemin complet. Pour la fenêtre graphique `sumo-gui` uniquement, il faut **XQuartz** (`brew install --cask xquartz` ou xquartz.org) ; le TP se fait en ligne de commande sans XQuartz (on peut ouvrir la GUI plus tard).

Le kit contient :

| Fichier / dossier | Rôle |
|---|---|
| `README.md` | résumé du kit |
| `AGENTS.md` | les règles que l'agent lit automatiquement (pas de Python par défaut, unités, vérifications…) |
| `data/laval.net.xml` | **réseau SUMO de référence** (validé, à copier dans `build/laval.net.xml`) |
| `data/laval.osm` | extrait OpenStreetMap du centre de Laval (source du réseau, pour le bonus « reconstruire avec `netconvert` ») |
| `data/corridor-ligne-a.txt` | les 42 arêtes du tronçon Marteau → Kellermann (ligne A, direction Bozées) |
| `data/flux-voitures-reference.csv` | 5 couples origine→destination pour la demande automobile |
| `data/gtfs.md` | lien et commandes pour télécharger le GTFS TUL |
| `data/mayenne_trafic.csv` + `data/mayenne_trafic.md` | comptages routiers réels de la Mayenne (Licence Ouverte 2.0) : TMJA par axe, ex. D57 et D31 — pour calibrer des scénarios crédibles (§7.5) |
| `data/attendus.md` | **table des points de contrôle** : ce que tu dois voir à chaque étape (OK / ÉCART) |
| `hello/` | mini-scénario SUMO de test |
| `docs/` | emplacement où décompresser l'archive séparée des supports de cours (`docs/supports-de-cours/`) — voir `docs/README.md` |
| `pannes/` | 3 fichiers cassés pour l'exercice de débogage (§7.3) |
| `exploration/` | dossier où OpenCode écrit les scripts et résultats d'exploration (§6.3) |
| `verifier.sh` / `verifier.ps1` | vérificateur en lecture seule (macOS / Windows), modes `entrees` et `sortie` |
| `journal-ia.md` | à créer : journal d'usage de l'IA |

---

## 1. Installer OpenCode Desktop et ouvrir le dossier

1. Lance l'installation d'OpenCode Desktop.
2. Au premier démarrage, **ouvre le dossier `tp-opencode-starter`** comme espace de travail (bouton *Open folder / Open project*).
3. Ouvre une session : **OpenCode a déjà des modèles gratuits intégrés**, sans compte (souvent affichés `opencode/…-free`, par ex. Big Pickle, DeepSeek V4.1 Flash Free, Hy4 flash Free, MiMo-V2.6-Flash Free…).
4. Tu peux tester tout de suite : demande-lui de lire `AGENTS.md` et de te le résumer en 3 phrases.

**Bon réflexe** : après chaque réponse de l'agent, regarde ce qu'il a réellement modifié (onglet *diff* / fichiers) et pose-lui une question de vérification (« montre-moi la commande que tu as lancée », « d'où sort ce chiffre ? »).

---

## 2. Configurer OpenRouter pour avoir plus de modèles gratuits

OpenCode a déjà des modèles gratuits ; **OpenRouter** est une deuxième source gratuite qui en ajoute d'autres (liste qui tourne chaque semaine).

1. Va sur https://openrouter.ai et crée un compte gratuit (**aucune carte bancaire** pour l'offre gratuite).
2. Menu **Keys** → **Create API key** → nomme-la par exemple `estaca-tp`, copie la clé `sk-or-...` (elle n'est affichée qu'une fois).
3. Dans OpenCode, ajoute ce fournisseur : tape **`/connect`** dans la session (ou passe par les réglages *Providers / Fournisseurs*) → choisis **OpenRouter** → colle la clé.
   - Si tu ne trouves pas l'entrée dans l'interface Desktop : demande à OpenCode de te guider, ou utilise la commande `opencode auth login openrouter --method key` dans un terminal.
   - **Ne colle jamais une clé dans une conversation**, un fichier du kit ou un rendu. En cas de fuite, supprime la clé sur OpenRouter et recrée-en une.
4. Vérifie : `/models` doit maintenant proposer des modèles **`openrouter/...`** (dont des modèles gratuits, souvent suffixés `:free`, p. ex. `glm-5.3` gratuit) **en plus** des modèles `opencode/...` déjà présents.

**Ce qu'il faut savoir sur OpenRouter (limites indicatives, décembre 2026)**
- `:free` : environ **20 requêtes/minute** et **50 requêtes/jour** sans crédit acheté ; **1 000/jour** après un éventuel achat unique de 10 $ (pas nécessaire pour le TP).
- Les modèles gratuits peuvent **changer ou disparaître** sans préavis. Si un modèle ne répond plus, change de modèle.
- **Données** : les offres gratuites peuvent utiliser tes échanges pour améliorer leurs modèles. Ici, on ne travaille que sur des **données publiques** (OpenStreetMap, GTFS TUL). N'envoie jamais mot de passe, clé, données personnelles ni document ESTACA non public.

---

## 3. Choisir et tester des modèles gratuits

1. Tape **`/models`** : choisis un modèle gratuit **`opencode/...`** puis commence une session.
2. Fais-lui faire une petite tâche de test (sans SUMO pour l'instant) :

   > *Lis `README.md`. Crée le fichier `build/essai-modele.md` avec trois lignes : ton nom de modèle, le système d'exploitation de cette machine, et la commande qui affiche le dossier courant. Montre-moi la sortie de la commande.*

3. Crée `journal-ia.md` à la racine et note : modèle utilisé, fournisseur (OpenCode / OpenRouter), tâche, réussite oui/non, remarques.
4. Refais le même test avec un second modèle gratuit **`openrouter/...`**. Compare : l'agent a-t-il bien appelé ses outils (écrire un fichier, lancer une commande) ? a-t-il inventé la sortie ? a-t-il été rapide ?
5. **Règle de survie** : si un modèle boucle, oublie d'écrire le fichier, invente des résultats ou renvoie une erreur de quota → `/models`, change de modèle, relance la tâche. Ne perds pas 10 minutes à « corriger » un modèle bloqué.

---

## 4. Manipulations de base dans le dossier de travail

Dans la session OpenCode, entraîne-toi à :

- Demander une explication de `AGENTS.md` : *« Quelles règles as-tu lues dans AGENTS.md ? Cite-les. »*
- Créer un dossier `build/` et un fichier `build/notes.md` avec 3 idées pour la suite.
- Faire lire un fichier, puis le modifier (ajoute une ligne).
- Regarder le **diff** (ce qui a changé), accepter ou refuser une action proposée.
- Lui demander d'exécuter une commande simple (`pwd` / `Get-Location` sur Windows, `ls` / `dir`).
- Ouvrir une nouvelle session (**`/new`**) quand tu changes d'étape, pour un contexte propre.

**À retenir** : OpenCode lit automatiquement `AGENTS.md` du dossier : c'est là que sont écrites les règles (unités, pas de Python par défaut, ne pas modifier le vérificateur, etc.).

---

## 5. Installer SUMO et faire le test « hello »

**SUMO** (Simulation of Urban MObility) est un simulateur de trafic **microscopique** open source : chaque véhicule (voiture, bus, piéton…) est simulé individuellement, seconde par seconde (suivi, changements de voie, feux, carrefours). Tout se configure par des **fichiers XML** et se lance en **ligne de commande** :

- `netconvert` : construit le réseau routier à partir d'OpenStreetMap (`.osm` → `.net.xml`)
- `duarouter` : calcule les itinéraires à partir de trajets origine→destination
- `sumo` : lance la simulation (headless) ; `sumo-gui` : la même avec une fenêtre graphique
- `*.sumocfg` : fichier XML de configuration qui relie réseau, itinéraires, période et sorties
- Sorties : `summary.xml` (comptages par pas de temps) et `tripinfo.xml` (un enregistrement par trajet terminé : durée, attente, distance…).

Vérifie l'installation :
- Windows : `C:\sumo\bin\sumo.exe --version` (ou `sumo --version` si le PATH est configuré)
- macOS : `/Library/Frameworks/EclipseSUMO.framework/Versions/1.28.0/EclipseSUMO/bin/sumo --version` (ou `sumo --version` si le dossier `bin` est dans le PATH)
→ tu dois voir `Eclipse SUMO sumo 1.29.0` (ou 1.28.0).

Puis lance le mini-scénario **`hello/`** (depuis la racine du kit) :

```text
cd hello
netconvert -n hello.nod.xml -e hello.edg.xml -o hello.net.xml
sumo -c hello.sumocfg --seed 42
cd ..
```

(Windows : si `netconvert` n'est pas reconnu, utilise `C:\sumo\bin\netconvert.exe` ; idem pour `sumo.exe`. macOS : ajoute le dossier `bin` du framework au PATH, ou appelle `…/bin/netconvert` et `…/bin/sumo` avec le chemin complet.)

Demande ensuite à OpenCode de lire `hello/summary.xml` et `hello/tripinfo.xml` et de te dire : combien de véhicules chargés, insérés, arrivés ? Tu dois trouver **10 chargés, 10 insérés, 10 arrivés, 0 en circulation, 0 téléportation**.

---

## 6. Le scénario Laval : réseau, exploration, bus TUL, voitures

### 6.1 Télécharger le GTFS TUL (toi-même)

Suis `data/gtfs.md` (PowerShell ou zsh) pour télécharger et décompresser le GTFS du réseau **TUL — Laval Agglomération** dans `data/gtfs/`. C'est une donnée publique officielle (licence ODbL, producteur Laval Agglomération).

Demande ensuite à OpenCode, **sans Python** (PowerShell sur Windows, zsh/awk sur macOS), de répondre à :

> *Dans `data/gtfs/`, trouve la ligne la plus fréquentée. Puis, pour la ligne A (`route_id=A`), identifie le service d'un lundi en période scolaire (décembre 2026) et la direction « Bozées » (`direction_id=1`). Donne les heures de passage à l'arrêt `Marteau` entre 07:00 et 09:00, calcule l'intervalle moyen, et propose une fréquence de modélisation arrondie à la minute. Montre la commande et les fichiers utilisés.*

Points de contrôle (à retrouver par toi-même, pas à recopier) :
- ligne la plus fréquentée : **A** ;
- service lundi période scolaire : `LAVAL_26-Lundi_PS-Lundi-20` (valide du 07/12/2026 au 28/06/2027) ;
- direction Bozées = `direction_id=1` ;
- 9 passages à Marteau entre 07:00 et 09:00 (07:11, 07:25, 07:39, 07:51, 08:03, 08:17, 08:27, 08:39, 08:49) → intervalle moyen ≈ **12,25 min** ;
- hypothèse retenue pour le modèle : **un bus toutes les 12 min = 720 s**.

### 6.2 Préparer le réseau de Laval

Le kit fournit le **réseau de référence** `data/laval.net.xml` (construit depuis `data/laval.osm` avec SUMO 1.29, validé, 879 arêtes, les 42 arêtes du corridor existent). Pour le tronc commun, **copie-le** dans `build/` (aucune reconstruction nécessaire) :

```text
mkdir build
cp data/laval.net.xml build/laval.net.xml
```

(Windows : `mkdir build` puis `copy data\laval.net.xml build\laval.net.xml`, ou laisse OpenCode le faire.) Vérifie que `build/laval.net.xml` existe (≈ 1,7 Mo). **Bonus optionnel** — reconstruire depuis OSM avec `netconvert` : demande à OpenCode de te montrer la commande (`netconvert --osm-files data/laval.osm -o build/laval.net.xml --geometry.remove --roundabouts.guess --ramps.guess --junctions.join --tls.guess --tls.guess-signals --tls.discard-simple --no-turnarounds --remove-edges.isolated --keep-edges.by-vclass passenger,bus --no-warnings`) ; selon la version de SUMO tu obtiens 879 à 885 arêtes, et les identifiants du corridor doivent rester les mêmes. En cas de souci, reviens au réseau de référence. Les avertissements `pj_obj_create: Cannot find proj.db` ou `SUMO_HOME is not set` sont sans effet sur le calcul.

### 6.3 Explorer les données avant de simuler (un script écrit par OpenCode)

**Avant de lancer la moindre simulation**, prends 10 minutes pour regarder les données et le réseau. C'est le premier vrai réflexe d'ingénieur augmenté : **c'est OpenCode qui écrit le code**, toi tu dis ce que tu veux savoir et tu vérifies.

1. Si ce n'est pas déjà fait, **installe Python maintenant** (voir §8.1). C'est le moment où il devient vraiment utile. Tu n'as pas besoin de savoir coder : l'agent écrit le script, tu l'exécutes et tu comprends l'idée en deux phrases.
2. Demande à OpenCode d'écrire un script dans `exploration/` et de le lancer :

   > *Avant de simuler, explore les données. Écris un script dans `exploration/` qui calcule et affiche dans `exploration/statistiques.md` : le nombre de lignes, d'arrêts et de courses ; la ligne la plus fréquentée ; les passages de la ligne A direction Bozées à l'arrêt Marteau entre 07:00 et 09:00 avec l'intervalle moyen. Produis aussi trois graphiques PNG : le nombre de courses par ligne, les passages de la ligne A à Marteau dans le temps, et une carte du réseau SUMO (`build/laval.net.xml`) avec le corridor de la ligne A en rouge. Explique-moi chaque chiffre et chaque graphique en une phrase.*

3. Ouvre les images produites (`exploration/*.png`) et `exploration/statistiques.md`. Demande à OpenCode de t'expliquer **ce que fait son script** (d'où viennent les données, ce que calcule chaque partie) — sans lire tout le code.

Points de contrôle de l'exploration (à retrouver dans `exploration/statistiques.md`) :
- **23 lignes**, **705 arrêts**, **6 111 courses** dans le GTFS ;
- ligne la plus fréquentée : **A** (1 179 courses) ;
- ligne A direction Bozées à Marteau, 07:00–09:00 : **9 passages**, intervalle moyen **12,25 min** ;
- sur la carte du réseau : **42/42 arêtes** du corridor de la ligne A visibles en rouge, réseau ≈ 885 arêtes (SUMO 1.28) ou 879 (1.29).

Les fichiers produits par OpenCode restent dans `exploration/` : tu les gardes pour ton compte rendu (et tu peux les montrer en soutenance).

### 6.4 Injecter la ligne A (bus)

Demande à OpenCode d'écrire `build/bus.rou.xml` :

> *Crée `build/bus.rou.xml` avec un type de véhicule `bus` (`vClass="bus"`, longueur 12 m, `maxSpeed="15"` m/s, `accel="1.2"`, `decel="4.0"`, `sigma="0"`), une route `lineA_corridor` dont les arêtes sont celles de `data/corridor-ligne-a.txt` (42 arêtes, séparées par des espaces, pas de virgules), et un flux `busA` de type `bus` sur cette route de 07:00 à 08:00 (`begin="25200"`, `end="28800"`) avec une période de **720 s** (12 min, justifiée par le GTFS).*

Structure attendue :
```xml
<routes>
  <vType id="bus" vClass="bus" length="12" maxSpeed="15" accel="1.2" decel="4.0" sigma="0"/>
  <route id="lineA_corridor" edges="...42 arêtes séparées par des espaces..."/>
  <flow id="busA" type="bus" route="lineA_corridor" begin="25200" end="28800" period="720"/>
</routes>
```

### 6.5 Générer la demande automobile

Demande à OpenCode d'écrire `build/voitures.trips.xml` à partir de `data/flux-voitures-reference.csv` :

> *Crée `build/voitures.trips.xml` à partir de `data/flux-voitures-reference.csv` : un type `car` (`vClass="passenger"`) et les 5 flux `v1`…`v5` avec leurs arêtes `from`/`to`, `begin="25200"`, `end="28800"`, `period="60"` (soit 60 véhicules/h par flux = 300 véhicules/h au total). Puis calcule les itinéraires avec `duarouter` : `duarouter -n build/laval.net.xml -r build/voitures.trips.xml -o build/voitures.rou.xml --no-warnings`.*

Points de contrôle : 5 flux de 60 véhicules = **300 voitures** attendues sur l'heure.

### 6.6 Configurer, contrôler les entrées, lancer la simulation

Écris (ou fais écrire par OpenCode) `build/scenario.sumocfg` :

```xml
<configuration>
  <input>
    <net-file value="laval.net.xml"/>
    <route-files value="voitures.rou.xml,bus.rou.xml"/>
  </input>
  <time>
    <begin value="25200"/>
    <end value="29400"/>
  </time>
  <processing>
    <time-to-teleport value="300"/>
  </processing>
  <output>
    <tripinfo-output value="tripinfo.xml"/>
    <summary-output value="summary.xml"/>
  </output>
  <report>
    <no-step-log value="true"/>
    <duration-log.statistics value="true"/>
  </report>
</configuration>
```

Avant de lancer SUMO, fais vérifier tes **fichiers d'entrée** par le vérificateur :

- macOS : `bash verifier.sh entrees` (depuis la racine du kit ; par défaut il lit `build/`)
- Windows : `.\verifier.ps1 -Mode entrees`

Tu dois voir **OK** (42 arêtes, 5 bus attendus, 5 flux voitures, `end ≥ 29400`). Si un point est en `FAIL`, lis la piste, corrige le fichier concerné, puis relance ce contrôle.

Puis lance depuis la racine du kit :

```text
sumo -c build/scenario.sumocfg --seed 42
```

(Windows : `C:\sumo\bin\sumo.exe`.) La simulation dure 1 h simulée mais seulement ~1 seconde réelle.

---

## 7. Vérifier, itérer, mettre des garde-fous

### 7.1 Lancer le vérificateur (lecture seule)

- **macOS** : `bash verifier.sh sortie build/summary.xml build/tripinfo.xml 5`
- **Windows** : `.\verifier.ps1 -Mode sortie -Summary build\summary.xml -Tripinfo build\tripinfo.xml -ExpectedBuses 5`

Il contrôle : `running=0`, `arrived=ended=loaded`, `collisions=0`, `teleports=0`, nombre de trajets dans `tripinfo` = `arrived`, **5 bus** terminés, et des durées moyennes plausibles pour bus et voitures. Chaque `FAIL` donne une **piste** en clair. Une ligne `INFO` (non bloquante) compare la durée moyenne du bus simulé à l'horaire officiel GTFS Marteau → Kellermann (540 à 720 s, moyenne ≈ 673 s) : le modèle sans arrêts va plus vite que la réalité — c'est une limite à discuter, pas un test. **Ne modifie jamais ce script.**

Avec les fichiers du kit tels quels (réseau `data/laval.net.xml` copié dans `build/`, graine 42), tu dois obtenir :
- `loaded = inserted = ended = arrived = 305` (300 voitures + 5 bus), `running = 0`, `collisions = 0`, `teleports = 0` ;
- durée moyenne **voitures ≈ 154 s**, **bus = 420 s** (constant, sigma = 0) ;
- vérificateur : **OK, tous les contrôles passent**.

### 7.2 Contrôles à la main (à écrire dans ton compte rendu)

1. **Nombre de bus** : 1 bus toutes les 720 s pendant 3 600 s → `3600 / 720 = 5` bus. Retrouve-t-on 5 lignes `busA.*` dans `tripinfo.xml` ?
2. **Fréquence GTFS** : intervalle moyen calculé ≈ 12,25 min → arrondi à 12 min. Hypothèse notée.
3. **Bilan des véhicules** : 300 voitures (5 flux × 3600/60) + 5 bus = 305 trajets terminés.
4. **Ordre de grandeur** : 2,4 km en 420 s → vitesse moyenne ≈ 20,6 km/h. Compare aussi à l'horaire officiel GTFS Marteau → Kellermann (540 à 720 s, moyenne ≈ 673 s) : notre bus simulé sans arrêts est ~40 % plus rapide que la réalité.

### 7.3 Exercice de débogage : les fichiers cassés (`pannes/`)

Le dossier `pannes/` contient **trois fichiers cassés**, chacun avec un seul problème. Pour chacun : remplace le fichier correspondant dans `build/`, relance SUMO, lance le vérificateur (`entrees` ou `sortie`), lis le message `FAIL` et sa piste, trouve la cause, corrige, relance jusqu'à **OK**. Garde une copie de tes fichiers de référence pour y revenir à la fin.

1. `pannes/bus-periode-600.rou.xml` → remplace `build/bus.rou.xml` ; relance `sumo -c build/scenario.sumocfg --seed 42` puis le vérificateur `sortie`.
2. `pannes/fin-trop-courte.sumocfg` → remplace `build/scenario.sumocfg` ; relance SUMO puis le vérificateur `sortie`.
3. `pannes/demande-trop-forte.trips.xml` → remplace `build/voitures.trips.xml` ; relance `duarouter -n build/laval.net.xml -r build/voitures.trips.xml -o build/voitures.rou.xml --no-warnings`, puis SUMO et le vérificateur `sortie`.

**Aucune correction n'est fournie dans le kit étudiant** — c'est à toi de lire le diagnostic et de trouver la cause. Ne modifie jamais le vérificateur.

**Leçon** : une sortie de simulation existe toujours, mais elle n'est valable que si les contrôles passent ; quand des véhicules sont bloqués (téléportations), lis les avertissements `Teleporting` de SUMO (véhicule et voie cités) : c'est un blocage à un carrefour prioritaire, un artefact du réseau OSM simplifié, pas une capacité réelle de Laval.

### 7.4 Reproductibilité

Même graine = même résultat ; note toujours la graine (`--seed 42`) et la configuration dans `journal-ia.md` / `resultats.md`. Relancer avec une autre graine (`--seed 123`) garde les comptages valides et peut faire varier légèrement les durées moyennes (≈ 1 %) : quelques mots suffisent, pas besoin de comparaison détaillée.

### 7.5 Jouer des scénarios (à demander à OpenCode — même méthode que nous)

Une fois le tronc commun terminé, tu peux **jouer des scénarios de politique de mobilité** en demandant à OpenCode de les construire avec toi, exactement comme on vient de le faire : il écrit le code, calibre, simule, tu vérifies et tu compares. Choisis-en un (ou propose le tien) :

| Scénario | Ce qu'on change | Données / hypothèses |
|---|---|---|
| **A — Référence calibrée** | Demande **voitures** calibrée sur les compteurs réels de la Mayenne (D57 centre **26 793 véh/j** permanent 2024 ; D31 près de Laval **15 017 véh/j**) + **toutes les lignes de bus TUL** (GTFS) + **vélos** à la part modale de référence (**3 %**) | TMJA = moyennes journalières annuelles, pas des débits horaires ni une matrice OD. Hypothèses explicites : pointe du matin = 5 % du TMJA par heure ; échelle d'étude réduite à ~210 voitures/h (facteur κ ≈ 0,10) pour rester dans la capacité du réseau OSM simplifié ; clé D57/D31 = 64 % / 36 % (issue des comptages). |
| **B — Plan vélo** | On passe la **part modale vélo de 3 % à 10 %**, à volume total de déplacements voiture+vélo constant : 16 trajets/h passent de la voiture au vélo | Mêmes hypothèses ; mesurer voitures/heure évitées, vélos en plus, temps de parcours voiture / bus / vélo. |
| **C — Fermeture du Bd des Tisserands (D57) aux voitures** | On ferme D57 aux voitures (bus et vélos autorisés) ; les voitures sont reroutées | Réseau fermé reconstruit, `duarouter` sur le réseau fermé ; mesurer allongement des itinéraires voitures, effet sur bus/vélos. |
| **D — Voie réservée bus / fréquence renforcée** | Réserver une voie ou doubler la fréquence de la ligne A en pointe | Comparer vitesse commerciale bus / voiture ; s'appuie sur les horaires GTFS réels. |
| **E — Hypercentre piéton / ZFE** | Restreindre l'accès voiture au centre (ex. Baclerie/Boissel) et reporter sur bus/vélo | Mesurer report modal, accès et temps de parcours bus. |
| **F — Ton scénario** | Propose une variante chiffrée et vérifiable | À valider avec l'enseignant. |

**Résultats mesurés dans notre démo (07:00–08:00, toutes lignes de bus TUL = 59 bus, `--seed 42`)** — ordres de grandeur à retrouver :
- **A — référence** : 275 véhicules arrivés (210 voitures, 6 vélos, 59 bus), 0 en circulation à la fin, 2 téléportations (micro-blocages bus) ; durée moyenne voitures ≈ 259 s, vélos ≈ 588 s, bus ≈ 516 s.
- **B — Plan vélo (10 %)** : 275 arrivés (194 voitures, 22 vélos, 59 bus), 2 téléportations ; voitures ≈ 259 s, vélos ≈ 575 s, bus ≈ 516 s. → 16 trajets/h déplacés vers le vélo ; à ce niveau de charge le réseau n'est pas congestionné, l'effet sur le temps voiture est donc quasi nul (il faudrait monter près de la capacité, ~220 voitures/h, pour voir la congestion — et le vérificateur le détecte).
- **C — fermeture Bd des Tisserands aux voitures** : 275 arrivés, 2 téléportations ; durée moyenne voitures ≈ 288 s (+29 s, +11 %), itinéraire moyen ≈ 2 415 m (+149 m), bus ≈ 516 s (inchangé, bus autorisés). → le report sur les rues parallèles se chiffre.

**Prompt à donner à OpenCode (scénario A)** :
> *Utilise `data/mayenne_trafic.csv` (compteurs de la Mayenne, Licence Ouverte 2.0) pour construire une demande voitures crédible, mais synthétique, sur les axes D57 et D31 du réseau de Laval : lis les compteurs, répartis un débit d'étude au prorata des TMJA, explicite chaque hypothèse (part de pointe, facteur d'échelle, part modale vélo 3 %). Écris un script de calibration dans `exploration/`, génère les flux voitures et vélos, route-les avec `duarouter`, construis le scénario avec toutes les lignes de bus TUL (horaires réels GTFS) et vérifie les résultats (téléportations, arrivées, temps de parcours par mode). Explique-moi chaque hypothèse en une phrase.*

Pour B ou C, même méthode : demande le scénario, laisse OpenCode écrire le script de calibration/fermeture réseau et vérifie que les différences sont bien celles attendues.

### 7.6 Ce que tu consignes à la fin

Crée `resultats.md` (à la racine ou dans `build/`) avec : source des données (OSM + GTFS, licence), hypothèses (période 720 s, demande 300 véh/h), commandes lancées, sorties clés, résultat du vérificateur, et ce que tu as vérifié toi-même à la main.

---

## 8. Python — fortement recommandé : débloque la pleine puissance d'OpenCode

Le tronc commun (étapes 0 à 7) fonctionne sans Python : tu peux toujours terminer le TP. **Mais prends le temps d'installer Python** — dès que possible, idéalement pour l'étape 6.3 — : c'est le levier qui fait passer OpenCode d'un assistant qui bricole des fichiers XML à un vrai coéquipier qui écrit et exécute des scripts, traite les données, calcule et vérifie avec toi. C'est aussi OpenCode qui écrira le script d'exploration de l'étape 6.3 et ses graphiques.

**Pourquoi c'est plus puissant.** Les agents IA sont très forts avec Python, leur langage de prédilection : des fichiers `.md` pour donner les règles (`AGENTS.md`), des scripts `.py` pour agir, des sorties reproductibles à contrôler. Avec Python, OpenCode peut écrire un script de traitement du GTFS, générer la demande avec `randomTrips.py`, utiliser `gtfs2pt.py`, calculer des indicateurs et construire un vérificateur automatique — au lieu de tout faire à la main en XML.

**Tu n'as pas besoin de savoir coder** : c'est l'agent qui écrit le code. Toi, tu lui demandes d'expliquer ce qu'il fait en termes simples, tu lances, tu vérifies. **OpenCode installe et vérifie avec toi**, jamais sans ton accord.

### 8.1 Installer Python (guidé par OpenCode)
- Windows : installe Python 3 depuis https://www.python.org/downloads/ (coche **« Add python.exe to PATH »**) ou `winget install -e --id Python.Python.3.12`. Vérifie : `py --version`.
- macOS : `brew install python` (si Homebrew est là) ou l'installateur python.org. Vérifie : `python3 --version`.
- Ensuite, pour le script d'exploration de l'étape 6.3 : demande à OpenCode de créer un `.venv` dans le dossier et d'y installer `pandas` et `matplotlib` (`.venv\Scripts\python -m pip install pandas matplotlib` sous Windows, `.venv/bin/python -m pip install pandas matplotlib` sous macOS). S'il n'y arrive pas, il peut écrire l'exploration en Python de base avec des fichiers SVG — le résultat visuel reste possible sans paquet.

### 8.2 C'est quoi un « paquet » ? (explication en 2 minutes, pas un cours)

- **Un paquet (ou bibliothèque)** = du code Python déjà écrit par d'autres, qu'on ajoute à Python pour ne pas tout réécrire. Python de base (la « bibliothèque standard ») suffit pour beaucoup de choses ; certains outils, comme `gtfs2pt.py`, réclament des paquets en plus.
- **`pip`** = l'outil qui installe ces paquets (fourni avec Python). `pip install pandas rtree` télécharge et installe les deux paquets depuis PyPI, le magasin officiel.
- **`pandas`** = des tableaux de données en code (comme un tableur programmable) : lire un CSV, filtrer, calculer des moyennes.
- **`rtree`** = un index spatial : retrouver rapidement ce qui est proche d'un point sur une carte (utilisé en interne par `gtfs2pt.py`).
- **`.venv`** = un dossier isolé qui contient une copie de Python et ses paquets pour ce projet, sans toucher au Python de l'ordinateur.

> Si Python affiche `ModuleNotFoundError: No module named 'pandas'`, c'est simplement qu'un paquet manque : demande à OpenCode de l'installer et de t'expliquer à quoi il sert.

**Premier pas — l'exploration de l'étape 6.3** : c'est le script que tu demandes à OpenCode (statistiques + graphiques dans `exploration/`). Demande-lui de t'expliquer en deux phrases comment il lit les fichiers GTFS et ce que chaque graphique montre.

**Ensuite — `randomTrips.py` (Python seul, sans paquets)** : il ne dépend que de `sumolib`, déjà livré avec SUMO. Demande à OpenCode de te montrer son aide (`python .../randomTrips.py --help`) puis de générer une demande aléatoire avec `--period 12 --seed 42` et de comparer avec ton scénario.

**Puis — `rtree` (et `pandas` déjà là) pour `gtfs2pt.py`** : dans le même `.venv`, installe `rtree`, puis demande à OpenCode de lire l'aide de `gtfs2pt.py` (outil SUMO qui transforme un GTFS en lignes de transport SUMO) et d'essayer de l'importer sur ta zone. C'est un défi exploratoire : garde ton scénario de référence intact.

---

## 9. Après le TP

- Conserve ton dossier et ton `journal-ia.md` : tu réutiliseras la méthode (fichier de règles `AGENTS.md`, cas de référence, vérificateur, graine fixe) pour l'**étape 2 (POC)** du projet Alpes 2030 — et Python (installé au §8) te fera gagner un temps considérable sur les scripts et les vérifications.
- **Avant le 31 décembre 2026** : réclame l'offre étudiante **Google AI Plus** (12 mois gratuits, vérification SheerID).
- **Avant le 5 janvier** : remise de l'étape 1 (proposition de projet).
- Questions / blocages : note-les et pose-les à Ghislain (ou via le créneau de soutien du jeudi 17 décembre matin).
