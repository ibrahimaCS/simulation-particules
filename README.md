# Simulation de particules 3D — Groupe 4

Simulateur de particules en trois dimensions écrit en **C (C99)**. Les particules subissent des forces (frottement, répulsion mutuelle, objets attracteurs et répulseurs), une caméra les filme selon 7 modes de mouvement, et le résultat est rendu en images puis assemblé en vidéo.

**Travail de groupe de 5 étudiants de l'ENSIIE.**

🌐 **Site du projet : https://ibrahimaCS.github.io/simulation-particules/**

---

## Résultats en vidéo

> Chaque vidéo est un scénario différent. Les paramètres sont donnés pour pouvoir rejouer la même scène.

### 1. Vue d'ensemble

100 particules aléatoires, 3 objets tirés au sort, caméra en orbite.

<video src="https://github.com/ibrahimaCS/simulation-particules/raw/main/videos/video1.mp4" controls muted width="100%"></video>

| Paramètre | Valeur |
|---|---|
| Particules | 100, rayon d'interaction 10 |
| Boîte | 100 × 100 × 700 |
| Temps | 250 itérations, dt = 1 |
| Objets | 3, aléatoires |
| Caméra | orbite autour de (50, 50, 350) |

### 2. Deux particules face à face

La scène la plus simple pour observer l'interaction entre particules : elles partent l'une vers l'autre, caméra fixe.

<video src="https://github.com/ibrahimaCS/simulation-particules/raw/main/videos/video2.mp4" controls muted width="100%"></video>

| Paramètre | Valeur |
|---|---|
| Particules | 2, saisies à la main : (30, 50, 350) vers +x et (70, 50, 350) vers −x |
| Temps | 120 itérations, dt = 0,5 |
| Objets | aucun |
| Caméra | statique |

### 3. Attracteur, répulseur et caméra de suivi

La caméra s'attache à la particule 0 et la suit, tandis que deux objets aux effets opposés agissent sur le groupe.

<video src="https://github.com/ibrahimaCS/simulation-particules/raw/main/videos/video3.mp4" controls muted width="100%"></video>

| Paramètre | Valeur |
|---|---|
| Particules | 50 |
| Objets | attracteur (masse 5) en (50, 50, 350), répulseur (masse 3) en (80, 20, 450) |
| Temps | 300 itérations, dt = 1 |
| Caméra | suivi de la particule 0, distance 50 |

### 4. Forte densité

200 particules et 5 objets : le simulateur tient la charge. La caméra pivote autour de son axe horizontal.

<video src="https://github.com/ibrahimaCS/simulation-particules/raw/main/videos/video4.mp4" controls muted width="100%"></video>

| Paramètre | Valeur |
|---|---|
| Particules | 200, rayon d'interaction 8 |
| Objets | 5, aléatoires |
| Temps | 250 itérations, dt = 1 |
| Caméra | rotation autour de l'axe φ |

### 5. Contrôles clavier (caméra libre)

Avancer, reculer, glisser sur le côté, zoomer, puis orbiter, touche par touche. Une légende indique la touche pressée.

<video src="https://github.com/ibrahimaCS/simulation-particules/raw/main/videos/video5.mp4" controls muted width="100%"></video>

---

## Fonctionnalités

- **Dynamique newtonienne** : accélération = somme des forces / masse, intégration d'Euler explicite.
- **Forces** : frottement fluide, répulsion entre particules (3ᵉ loi de Newton), attraction ou répulsion par des objets de l'environnement.
- **Parois** : rebond miroir sur les six faces de la boîte.
- **Objets** : jusqu'à 5, avec masse et position, placés à la main ou au hasard.
- **Initialisation** des particules : aléatoire, manuelle ou par défaut.
- **Lois de tirage** : uniforme, exponentielle, normale (Box-Muller), discrète.
- **7 modes de caméra** : statique, translation, orbite, rotation en Z, rotation en φ, suivi d'une particule, caméra libre.
- **Sorties** : image unique, animation complète (images PPM puis vidéo), mode temps réel avec `ffplay`.
- **Interface web** en PHP pour régler les paramètres depuis un navigateur.

## Contrôles clavier (caméra libre, mode par défaut)

| Touche | Action |
|---|---|
| `z` / `s` | avancer / reculer le long de l'axe Z |
| `a` / `d` | déplacement latéral |
| `+` / `-` | zoom avant / arrière |
| `o` | orbite autour du point visé |
| `q` | quitter la simulation |

Les touches se tapent dans le terminal qui a lancé `./bin/Simulation`, pas dans la fenêtre vidéo.

## Installation et utilisation

```bash
sudo apt install build-essential ffmpeg php-cli
mkdir -p obj bin output
make
./bin/Simulation
```

Interface web :

```bash
make interface      # puis http://localhost:8000/interface.php
```

Produire une vidéo à partir des images générées (animation complète) :

```bash
ffmpeg -framerate 30 -i output/env-%d.ppm \
       -c:v libx264 -pix_fmt yuv420p -crf 28 -an video.mp4
```

| Commande | Effet |
|---|---|
| `make animate` | affiche les images avec ImageMagick |
| `make ffplay` | lit les images `env-%d.ppm` avec `ffplay` |
| `make clean` | supprime les objets et l'exécutable |
| `make fclean` | supprime les images générées |

## Lot I.1 — rebond dans une enceinte circulaire

Pour une particule en `p` avec la vitesse `v` dans un cercle de centre `O` et de rayon `R` :

- instant d'impact : racine positive de `a·t² + b·t + c = 0`, avec `a = ‖v‖²`, `b = 2·v·(p − O)`, `c = ‖p − O‖² − R²` ;
- point d'impact : `p_impact = p + t·v` ;
- normale : `n = (p_impact − O) / R` ;
- rebond élastique : **`v' = v − 2 (v·n) n`**.

Le détail et la validation (script R) sont dans le rapport du lot.

## Organisation du code

| Module | Rôle |
|---|---|
| `vector` | vecteurs 3D, rotations, intersection avec un plan |
| `particule` | position, vitesse, accélération, masse |
| `environment` | boîte, forces, objets, parois, pas de temps |
| `camera` | position, visée, modes de mouvement |
| `distribution` | tirages aléatoires |
| `interface` | rendu des images, mode temps réel |
| `input` | lecture du clavier sans attendre Entrée |
| `main` | dialogue avec l'utilisateur |

## Équipe

Projet réalisé par un groupe de 5 étudiants :

- Jean François Sagne
- Khadidiatou Coura Sabaly
- Alassane Sane
- Ibrahima Diaby
- Max Moctar Diop

