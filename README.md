# Shionami Source

Dépôt de sources pour Shionami (français), au format natif Shionami :

- `index.json` : schéma `shionami/connections-1`
- `sources/<id>.json` : schéma `shionami/source-1`
- `preferences.json` : schéma `shionami/preferences-1`

## Ajouter le dépôt dans Shionami

Copie ce lien :

```
https://raw.githubusercontent.com/Raph-73/Shionami-source/main/index.json
```

Dans Shionami, ouvre **Profil → Réglages → Sources → Avancé**. Colle le lien. Vérifie la liste des sources, puis installe-les toutes.

Tu peux aussi coller le lien du dépôt : https://github.com/Raph-73/Shionami-source

Le fichier `registry/importable.json` fait la même chose, avec des chemins relatifs (`../sources/...`).

## Sources incluses

| Source | Site | Moteur | État |
|---|---|---|---|
| Poseidon Scans | https://poseidon-scans.net | `pages` | Manga complet : accueil, recherche, fiche, chapitres, pages |
| Sushi Scan | https://sushiscan.net | `pages` | Manga complet : accueil, recherche, fiche, chapitres, pages |
| Mugiwara | https://www.mugiwara-no-streaming.com | `series` | Catalogue, recherche, fiches et listes d'épisodes. Lecture vidéo partielle |
| Franime | https://franime.fr | `series` | Catalogue et recherche (via Kitsu). Pas de lecture vidéo |

### Limites connues

- **Mugiwara** : la fiche suit la saison la plus récente de la série. Les épisodes des saisons en diffusion ne sont pas lisibles. La lecture passe par le lecteur `ansembed` ; beaucoup de liens anciens sont morts. Les liens `uqload` ne sont pas gérés.
- **Franime** : la recherche et l'affichage passent par Kitsu et `api.franime.fr`. La lecture vidéo demande un déchiffrement JavaScript (`watch2`) que le format Shionami n'accepte pas. Aucun flux n'est renvoyé.

## Structure

```
index.json               index natif Shionami (à coller dans Avancé)
registry/importable.json même index, chemins relatifs
sources/                 sources natives
preferences.json         préférences
repository.json          ancien index (format Synthetiq Player, refusé par Shionami)
catalogue.json           ancienne copie locale de l'index
modules/<slug>/          anciens modules JavaScript
packages/                anciens ZIP des modules
bundles/                 ancien bundle des 4 modules
```
