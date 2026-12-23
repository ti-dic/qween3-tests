# 🌲 Promenade en forêt 3D

Une petite forêt explorable en vue subjective, tenue dans **un seul fichier HTML autonome** (`foret3d.html`, ~1300 lignes). Aucune dépendance externe hormis Three.js (chargé en local depuis `three.min.js`, r128).

## 🎮 Contrôles

| Touche | Action |
|--------|--------|
| Clic sur l'écran | Entrer dans la forêt (capture souris + démarre l'audio) |
| Z/W/Q/S ou flèches | Se déplacer |
| Souris | Regarder autour de soi |
| Maj | Courir |
| Échap | Libérer la souris |

## 🌍 Le monde

- **Terrain** : plane ondulé (sin/cos) de 220×220 m, texture d'herbe procédurale (canvas 256×256, hachures + taches de terre, répétée 24×24)
- **Claireière centrale** : rayon 7 m au point de départ, sans arbres
- **Brouillard** : 25–130 m, suit la couleur du ciel
- **Ombres** : PCFSoftShadowMap, shadow map 2048×2048

## 🌳 Végétation

- **850 arbres** (55 % de sapins en cônes superposés, 45 % de feuillus en sphères), espacement minimal 1.7 m → forêt très dense
- **260 buissons** organiques (3–6 sphères déformées par buisson), texturés avec `textureFeuillage()` (600 petites feuilles vertes variées)
- **200 fougères** avec vraies frondes pennées texturées (`textureFougere()` : nervure centrale + 22 paires de folioles décroissantes), 6–10 frondes en éventail radial
- **400 fleurs 3D** : 5–7 pétales en couronne + cœur jaune + tige verte
- **40 rochers** (Dodécaèdre déformé)
- **Collisions joueur/arbres** : push-out radial simple (rayon tronc + 0.45)

## 🦋 Faune animée

### Oiseaux (12, meshes 3D)
- Corps sphère allongé + ventre clair + tête + bec cône orange + 2 ailes triangulaires qui **pivotent réellement** (rotation.z) + queue
- Vol en cercle (rayon 15–55 m, hauteur 8–20 m), orientation dans la tangente, battement d'ailes individuel (5–9 Hz), léger roulis dans les virages
- 4 teintes de plumage : noir, brun, gris, rougeâle
- **Prédation des papillons** : un oiseau en vol circulaire peut (0.2 %/frame) repérer un papillon dans un rayon de 12 m et le poursuivre à 4.5 m/s (battement d'ailes accéléré ×1.8). La poursuite dure 3–7 s max ; à capture (< 0.5 m) le papillon est « mangé » et réapparaît sur une fleur éloignée (> 20 m). Si le papillon s'échappe ou que le timer expire, l'oiseau abandonne et reprend son cercle.

### Papillons (20, meshes 3D)
- Ailes triangulaires double-face, 5 couleurs (orange, rose, violet, blanc, bleu)
- **Comportement butineur** : chaque papillon choisit une fleur cible proche (< 8 m), vole vers elle (interpolation douce de la hauteur), butine 1.5–4.5 s, puis repart vers une autre fleur
- Battement d'ailes 8–14 Hz, ondulation sinusoïdale, orientation vers la direction de vol

### Animaux au sol (24, modèles 3D GLB + primitives)
- **Modèles 3D réels** (Quaternius Ultimate Animated Animal Pack, CC0) : cerf, renard, loup, rat, grenouille, abeille — chargés depuis `models/*.glb` via GLTFLoader
- **Lièvres** : corps allongé, ventre clair, longues oreilles dressées, yeux, queue ronde. Dérivent au sol, **fuitent à 2.5× quand le joueur approche (< 6 m)**
- **Écureuils** : corps, ventre, oreilles pointues, **queue en panache** caractéristique. Cycle de vie en 4 états : errance au sol → 30 % de chance de gravir un arbre proche (< 8 m) → escalade du tronc (2.2 m/s jusqu'à 2.5 m) → observation (1.5–4.5 s, tangage) → descente (3 m/s) → retour au sol
- **Sangliers** : corps massif, tête avec groin, défenses. Fouinent au sol (tête penchée, groin qui remue)
- **Souris** : petites, oreilles rondes, queue fine. Dérivent rapidement au sol
- **Biches** : corps élancé, bois (50 % de chance), queue courte. Vitesse élevée (2–3.5 m/s)

## 🌙 Ciel et cycle jour/nuit

- **Cycle complet en 240 s** : minuit → aube → midi → crépuscule → nuit
- Soleil et lune (disques sphériques, `fog: false`) traversent le ciel ; la lune a une **texture procédurale** (mers lunaires, 90 cratères éclairés haut-gauche, terminateur en phase)
- Ciel interpolé : nuit `#0a1026` → jour `#9fc7e8`, teinté orangé au crépuscule
- **900 étoiles** (Points) qui apparaissent la nuit
- **26 nuages** en sprites texturés (amas de blobs flous, 6 variantes), dérivent lentement à 60–100 m d'altitude
- Lumières : hémisphérique + directionnelle (soleil) + directionnelle bleutée (lune, intensité 0.25 la nuit)

## 🔊 Audio (100 % synthétisé, Web Audio API)

- **Vent** : bruit rose filtré passe-bande (400 Hz), gain modulé par 2 LFO (rafales lentes + balayage de fréquence). Monte légèrement en courant
- **Oiseaux sonores** : pépiements aléatoires toutes les 1.8 s (2–5 notes glissées 1800–4000 Hz, sinus, enveloppe exponentielle)
- L'audio ne démarre qu'au premier clic (contrainte navigateurs)

## 🎨 Textures procédurales (canvas, zéro image externe)

| Texture | Contenu |
|---------|---------|
| `textureEcorce()` | 64×128, striations verticales brunes |
| `textureHerbe()` | 256×256, 5000 hachures + taches de terre, repeat 24×24 |
| `textureFeuille()` | 32×32, ellipse dégradée (feuilles tombantes) |
| `textureFeuillage()` | 128×128, 600 petites feuilles vertes variées (sapins, buissons) |
| `textureFougere()` | 64×256, fronde pennée : nervure + 22 paires de folioles |
| `textureLune()` | 256×256, mers + cratères + terminateur |
| `textureNuage()` ×6 | 256×128, amas de blobs flous |

Hasard stable : `mulberry32()` (PRNG déterministe) pour les textures.

## ⚙️ Architecture du code

Tout tient dans une IIFE unique, ordonnée ainsi :
1. Réglages (constantes NB_*, TAILLE_MONDE, DUREE_JOUR…)
2. PRNG + textures procédurales
3. Scène, caméra, renderer, lumières
4. Sol ondulé + `hauteurSol(x, z)`
5. Géométries partagées + matériaux
6. Arbres (`creeArbre`, placement avec `placementLibre`)
7. Buissons, fougères, fleurs 3D, rochers
8. Oiseaux 3D, papillons, animaux au sol (+ leurs fonctions `animer*`)
9. Joueur + contrôles (pointer lock, clavier, souris)
10. Audio (vent, oiseaux)
11. Feuilles mortes (InstancedMesh, tombent des arbres)
12. Ciel : étoiles, soleil/lune, nuages, `cycleJourNuit()`
13. Boucle principale `requestAnimationFrame`

## 🚀 Lancement

```bash
cd /home/ti_dic/dev/html
python3 -m http.server 8080
# → http://localhost:8080/foret3d.html
```

Three.js est servi en local (`three.min.js`, 603 Ko) : la page fonctionne **hors ligne** une fois chargée.

## 📦 Dépendances

- **Three.js r128** (`three.min.js`, 603 Ko) : moteur 3D
- **GLTFLoader** (`GLTFLoader.js`, 95 Ko) : chargeur de modèles glTF/GLB
- **Modèles 3D d'animaux** (`models/*.glb`, ~3.5 Mo total) : Quaternius Ultimate Animated Animal Pack (CC0)
  - Deer.glb (647 Ko), Fox.glb (577 Ko), Wolf.glb (595 Ko)
  - Rat.glb (538 Ko), Frog.glb (574 Ko), Bee.glb (189 Ko)

## 📝 Notes techniques

- Les sprites 2D ont été remplacés par des meshes 3D pour oiseaux et animaux (visibles sous tous les angles)
- Les feuilles mortes naissent **des arbres** (pas du ciel) et retombent en cycle
- Performance : géométries et matériaux partagés, InstancedMesh pour les feuilles, ~850 arbres sans problème sur un GPU récent
- Le cycle jour/nuit commence à l'entrée dans la forêt (pas avant)

## 🎯 Idées d'évolution possibles

- Bruissement du vent dans les feuillages (vertex shader)
- Ciel étoilé réaliste avec voie lactée
- Eau (mare, ruisseau) avec reflections
- Météos / lucioles la nuit
- Sons d'animaux (frouissement, craquement)
- Minimap ou boussole 3D