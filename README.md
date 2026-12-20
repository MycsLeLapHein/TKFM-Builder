# TenkafuMA - Builder d'équipe

Outil personnel de composition d'équipe et de suivi quotidien pour le jeu TenkafuMA. Une seule page statique : un onglet Builder (recherche dans la base de 245 personnages, meilleures compos, enregistrement et copie des compos, section « Mes compos ») un onglet Obtenir (persos absents du roster, par rôle manquant puis tier ; tiers et modes d'obtention dérivés par règle, ajustables via `window.OBTENIR_OVERRIDE`. `data/characters.js` porte `acquisition` (limite/permanent, depuis `isLimited` de TKFM-Data-Room ; N et R toujours permanent) et `tier` (S à D selon maxStars, puis liste méta)) et un onglet Suivi (farm, clés, discipline).

Tout est local : aucune requête sortante, aucune API au runtime, aucune dépendance externe. Le roster est sauvegardé dans le localStorage sous la clé `tkfm_roster`, l'état du suivi sous `tkfm_track` (clés stables). Le bouton Reset restaure le roster de départ.

## Contenu

- `index.html` : l'application (HTML, CSS et JS inline)
- `README.md` : ce fichier
- `data/characters.js` : `window.CHARACTERS`, base de 245 personnages (id, nom, nom natif, élément, rôle, rareté, maxStars, date de sortie, initHP, initATK, image)
- `img/` : un portrait `<id>.png` (128x128) par personnage.

## Utilisation

Ouvrir `index.html` par double-clic, ou publier sur GitHub Pages.

## Mettre en ligne sur GitHub Pages

1. Mettre `index.html`, `README.md`, `data/` et `img/` à la racine d'un dépôt.
2. Settings, Pages, "Deploy from a branch", branche `main`, dossier `/ (root)`, Save.
3. Le site est disponible après environ une minute sur `https://<login>.github.io/<dépôt>/`.

## Crédits

- Données et portraits : [TKFM Data Room](https://github.com/hinorpio/TKFM-Data-Room) (hinorpio)
- Visuels des personnages : SG Art Inc.

## Versionnement du cache

`APP_VERSION` (en tête du script de `index.html`) versionne le paramètre `data/characters.js?v=<N>` (cache de données). Elle ne vide plus la box : le roster (persos ajoutés, étoiles, inclusions) est conservé d'une version à l'autre ; seuls l'id, les étoiles et les choix de l'utilisateur sont stockés, élément/rôle/rareté sont relus de la base. L'export et l'import de la box se font en CSV (`TenkafuMA_Box.csv`) via les boutons en haut à droite. Les anciennes clés `tkfm_roster_v<N>` / `tkfm_track_v<N>` sont migrées une fois puis supprimées. La version s'affiche en bas de page.

**À chaque modification des données ou de structure, incrémenter `APP_VERSION` d'une unité.** Le bouton « Forcer le rechargement des données » vide tout le localStorage de l'app et recharge la page ; Reset remet seulement le roster à la liste préremplie.
