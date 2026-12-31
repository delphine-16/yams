# Changelog

> **À maintenir à chaque session de travail** : ajouter un bloc daté listant les changements, avant de committer/pousser. Ainsi on sait toujours où on en est.

Historique des évolutions du projet Yams.

## 2026-12-31
- Correction : saisir un chiffre dans une case ne ramène plus le tableau vers la gauche. L'ouverture du clavier virtuel déclenche un redimensionnement qui recalculait la largeur et remettait le défilement à zéro ; la position est désormais conservée (recalcul de largeur et mise au point sur la case comprise).
- Correction : au-delà de 3 manches, valider une suite ou rayer une case ne ramène plus le tableau vers la gauche. La largeur de la carte est désormais appliquée avant de restaurer la position de défilement (l'ancien ordre recadrait le défilement, jusqu'à 56 px de perte).
- Un clic en dehors du tableau referme la case ouverte par erreur (saisie d'un total, Grande/Petite Suite, bouton « Rayer ») et rétablit son affichage normal. Une valeur numérique déjà tapée reste enregistrée.
- Hauteur des lignes fixe (43 px) en portrait : le tableau n'est plus étiré ni comprimé selon la hauteur de l'écran. S'il reste trop haut pour l'écran, il défile dans son cadre (jamais la page).
- Cadre blanc : bordure de 6 px sur les quatre côtés, et le cadre s'arrête 6 px sous le tableau (plus de bande blanche vide d'une quarantaine de pixels en bas).
- Largeur de la carte indépendante du nombre de manches choisi : elle affiche toujours 3 manches entières au maximum (moins si elles ne tiennent pas en largeur), sans colonne étirée ni début de manche suivante au bord droit. Choisir 3, 6 ou 10 manches donne la même largeur (4 px d'écart, dus au masquage du séparateur de la manche suivante).
- La page garde la largeur nécessaire aux boutons et la carte est centrée.
- Ligne des boutons toujours sur une seule ligne en portrait : pas de retour à la ligne, libellés insécables, espacement de 8 px, taille de police réduite automatiquement sur les écrans étroits (13 px, jusqu'à 10 px vers 600 px de large).
- Marge sous la ligne des boutons portée à 24 px (20 px au-dessus).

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
