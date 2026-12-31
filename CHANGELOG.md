# Changelog

> **À maintenir à chaque session de travail** : ajouter un bloc daté listant les changements, avant de committer/pousser. Ainsi on sait toujours où on en est.

Historique des évolutions du projet Yams.

## 2026-12-31
- Bordure blanche du cadre portée à 6 px (au lieu de 4) sur les quatre côtés.
- Espacement entre les boutons porté à 8 px (au lieu de 4), toujours sur une seule ligne.
- Ligne des boutons toujours sur une seule ligne en portrait : pas de retour à la ligne, libellés insécables, taille de police réduite automatiquement sur les écrans étroits (13 px, jusqu'à 10 px vers 600 px de large).
- Largeur de l'ensemble réduite en portrait : la carte du tableau n'affiche plus que des manches entières, sans colonne coupée ni début de la manche suivante au bord droit ; la page, elle, garde la largeur nécessaire aux boutons (une seule ligne) et la carte est centrée.
- Marge sous la ligne des boutons portée à 24 px (20 px au-dessus).
- Marges latérales dans le cadre blanc revenues à 4 px, comme en haut et en bas.
- Le cadre blanc s'arrête à 4 px sous le tableau (marge du bas identique à celle du haut), au lieu de laisser une bande blanche vide d'une quarantaine de pixels.
- Hauteur des lignes fixe (43 px) en portrait : le tableau n'est plus étiré ni comprimé selon la hauteur de l'écran. S'il reste trop haut pour l'écran, il défile dans son cadre (jamais la page).

## 2026-12-30
- Tablette en portrait : la feuille de score tient dans l'écran, sans défilement vertical (l'historique des parties reste défilant).
- Prénoms des joueurs limités à 8 caractères et colonnes assez larges pour les afficher en entier ; défilement horizontal dès que le tableau dépasse l'écran (2 joueurs : à partir de 4 manches).
- Conservation du défilement horizontal après validation ou rayage d'une case (les suites ne renvoient plus le tableau à gauche).
- Mise à jour PWA plus fiable : cache `yams-v4`, page récupérée sans cache HTTP et vérification du service worker sans cache.
- Séparation plus épaisse (3 px) entre les manches dans tout le tableau.
- Petit espace à gauche de l'encadré des prénoms (padding interne du champ inchangé).
- Masquage de la bande visible à gauche de la colonne fixe AS/DEUX pendant le défilement horizontal, en conservant la bordure blanche du cadre (liseré de 1 px résiduel supprimé).
- Colonne fixe AS/DEUX stabilisée : plus de décalage au début du défilement horizontal.
- Retour au défilement horizontal libre (suppression de l'accroche par manches).

## 2026-10-18
- Alignement de la couleur du point (`·`) des cases Grande/Petite Suite sur celle des autres cases.

## 2026-10-17
- Ajout de la **PWA** : `manifest.json`, `service-worker.js`, icônes (`favicon.png`, `favicon-192.png`, `favicon-512.png`).
- Déploiement sur **GitHub Pages**.
- Remplacement des icônes générées par le favicon personnalisé.

## 2026-10-16
- Hauteur des cases numériques et des suites portée à **42px** (uniforme).
- Bonus **Petite Suite** passé de +30 à **+40**.
- **TOTAL 3** (Le Plus / Le Moins) = 0 si l'une des deux cases est vide **ou rayée**.
- Padding des éditeurs (champ « pts » / bouton « Rayer ») aligné sur les suites.

## 2026-10-15
- **Bonus automatiques** : Brelan +10, Full +20, Carré +30, Grande Suite +40, Petite Suite +30, Yam +50, et +10 si le total AS→SIX atteint 40 — affichés dans les libellés.
- **« Rayer » une case** (éliminer une combinaison sur un tour).
- **Gagnant de chaque manche** surligné.
- **Couleur différente par manche** (sans rouge ni bleu).
- Bouton « Nouvelle partie » en violet.
- Corrections de bugs : ids de joueurs dupliqués, rayer plusieurs cases, cases vides affichées à 80px (classe `.empty`).

## 2026-10-14
- **Version initiale** : calcul des points, saisie inline (clic pour éditer), historique des parties, tests Node (`test/scoring.test.js`).

## À venir (prévision)

- **Synchronisation des parties entre appareils** via une **base de données** (Supabase) et une **authentification** (email / mot de passe), pour retrouver les mêmes parties sur PC et mobile.
