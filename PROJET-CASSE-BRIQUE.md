# Projet : Casse-Brique (clone d'Arkanoid)

**Date :** décembre 2026 · **Statut :** terminé (demande de l'utilisateur : « on arrête »)
**Fichier :** `/home/ti_dic/dev/test/casse-brique.html` — HTML unique, autonome, aucune dépendance, fonctionne hors ligne.

## Concept
Jeu de casse-brique jouable dans un navigateur (canvas 480×640), 10 niveaux, inspiré d'Arkanoid avec des ennemis mobiles façon Popcorn.

## Mécaniques

### Briques (motifs définis par chaînes de 12 caractères dans `LEVELS`)
- `X` classique (1 coup, 10 pts) · `S` renforcé (2 coups, 25 pts) · `T` blindé (3 coups, 50 pts) · `M` métal indestructible · `.` vide
- Les 10 niveaux : Échauffement, Damier, Pyramide, Rayures, Échasses, Diamant, Forteresse, Zigzag, Colonnes, Bunker, Final (le tableau en contient 11 entrées, le HUD affiche /10 — léger décalage cosmétique non corrigé à la demande de l'utilisateur).

### Ennemis mobiles (façon Popcorn)
- Apparaissent à partir du niveau 3 (index ≥ 2) : 1 ennemi, +1 tous les 3 niveaux, PV croissants (affichés `×N`).
- Déplacement libre avec flottement sinusoïdal, rebond sur les bords ; la balle rebondit dessus (réflexion sur la normale).
- 75 pts à la destruction ; 50 % de chance de lâcher un bonus ; **tuer un monstre accélère toutes les balles de 8 %**.
- Le niveau se termine quand toutes les briques destructibles ET tous les ennemis sont éliminés.

### Accélération de la balle
- Fonction `boostBall(b, facteur)` : chaque impact sur une brique accélère la balle de **2 %**, plafond de sécurité à vitesse 12.

### Bonus (drops aléatoires à 12 % par brique détruite)
- `E` raquette large (150 px) · `S` ralentissement (×0,7) · `B` multi-balles (+2 par balle) · `♥` vie (max 6)
- **Cumulatifs** : les compteurs `expandT`/`slowT` s'additionnent (`+=`), pas de réinitialisation.

### Raquette
- Animation de largeur **douce** (interpolation exponentielle ×0,12 par frame) avec **centre fixe** pendant la transition.
- Réflexion de la balle selon le point d'impact (angle max 60°).

### Divers
- Audio Web Audio API (bips générés, aucun fichier son), screen shake, HUD score/niveau/vies, pause (P/Échap), contrôles clavier + souris + tactile.
- Vitesse de base croissante : `3.4 + niveau × 0,28`.

## Historique des correctifs (utiles si reprise)
1. **Plantage à la mort d'un monstre** : le drop utilisait un type `"BL"` absent de `DROP_INFO` → TypeError au rendu. Corrigé en `"B"`.
2. **Bonus non cumulatifs** : compteurs réinitialisés au lieu d'additionnés → passés en `+=`.
3. **Accélération brique** : ajout de `boostBall` (+2 %/impact, plafond 12).

## Vérifications effectuées
- Syntaxe JS validée via `new Function()` sous Node à chaque modification : OK.
- Ouverture navigateur via `xdg-open` : fonctionnel.