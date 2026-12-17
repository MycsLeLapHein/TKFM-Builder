# TenkafuMA - Builder d'équipe

Outil personnel de composition d'équipe et de suivi quotidien pour le jeu TenkafuMA. Une seule page statique : un onglet Builder (recherche dans la base de 128 personnages, meilleures compos de 5) et un onglet Suivi (farm, clés, discipline).

Tout est local : aucune requête sortante, aucune dépendance externe. L'état est sauvegardé dans le localStorage du navigateur (deux clés : `tkfm_builder_v1` et `tkfm_suivi_v1`).

## Contenu

- `index.html` : l'application (HTML, CSS et JS inline)
- `README.md` : ce fichier
- `data/characters.js` : base des personnages (id, nom, rôle, étoiles, élément, image)
- `img/` : un portrait `char_small_<id>.png` par personnage de la base

## Utilisation

Ouvrir `index.html` par double-clic, ou publier sur GitHub Pages.

## Publier sur GitHub Pages

1. Mettre `index.html`, `README.md`, `data/` et `img/` à la racine d'un dépôt.
2. Settings, Pages, "Deploy from a branch", branche `main`, dossier `/ (root)`, Save.
3. Le site est disponible après environ une minute sur `https://<login>.github.io/<dépôt>/`.

## Crédits

- Données et portraits : [purindaisuki/tkfmtools](https://github.com/purindaisuki/tkfmtools) (licence MIT)
- Visuels : SG Art Inc.
