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

Le bouton « Check for updates » de l'app lit un flux de mise à jour séparé : `updates.json` (à la racine), `registry/updates.json` et `registry/updates-62.json`. Ils reprennent l'index avec le format de chaque source sur les connexions, comme le dépôt kas021.

## Sources incluses

| Source | Site | Moteur | État |
|---|---|---|---|
| Poseidon Scans | https://poseidon-scans.net | `pages` | Manga complet : accueil, recherche, fiche, chapitres, pages |
| Sushi Scan | https://sushiscan.net | `pages` | Manga complet : accueil, recherche, fiche, chapitres, pages |
| Mugiwara | https://www.mugiwara-no-streaming.com | `series` | Accueil, recherche, fiche, épisodes et lecture vidéo (HLS) |
| Franime | https://franime.fr | `series` | Accueil et recherche (via Kitsu). Fiche via `api.franime.fr`. Pas de lecture vidéo |

### Limites connues

- **Mugiwara** : la fiche lit la saison indiquée par le résultat choisi (base + saison). La lecture passe par le lecteur `ansembed` du site, qui donne un flux HLS (`*.vmptp.online`, `*.vmpx.online`). Les autres lecteurs (`uqload`, `caseyseemavoid`) demandent du JavaScript et ne sont pas utilisés. La recherche ne renvoie que le premier résultat du site, avec l'ID AniList lu sur sa page catalogue. Quelques vieux épisodes ont un lien `ansembed` mort côté site (par exemple One Piece VOSTFR épisodes 1 et 2) : l'app affiche alors « La lecture video n'est pas disponible ».
- **Franime** : la lecture vidéo demande un déchiffrement JavaScript (`watch2`) que le format Shionami n'accepte pas. Aucun flux n'est renvoyé.
- **Lancer un épisode depuis une fiche AniList** : l'app cherche le titre sur chaque source d'anime. Franime cherche sur Kitsu (en-tête `Accept: application/vnd.api+json` obligatoire) puis ouvre la fiche via `api.franime.fr` (protégé par Cloudflare). Mugiwara cherche sur `/api/search` : le site exige des en-têtes `Origin` et `Referer` de même origine (l'app les remplit avec l'origine déclarée). Mugiwara garde le premier résultat, lit l'ID AniList sur sa page catalogue (`anilist.co/anime/...`) et le met dans la carte (`catalogueId`, comme AniKage). La fiche renvoie le même `catalogueId`. `preferences.json` active `catalogueIds` pour `series.mugiwara`. Une recherche vide renvoie une carte récente. Les en-têtes restent limités à `Accept`, `Origin` et `Referer` (`{origin.site}`), comme les sources officielles.
- **Lignes de test temporaires** : `Mugiwara 11` à `Mugiwara 18` (`series.mugt11` à `series.mugt18`) servent à repérer le contrôle de sécurité qui refuse Mugiwara 2.2.x. Chacune reprend Mugiwara 2.1.5 (installée) avec l'ID AniList et des étapes neutres en plus : 11 = 7 étapes dans la recherche (44 au total), 12 = 8 (45 au total), 13 = 10 (47 au total), 14 = 24 étapes dans la fiche (46 au total), 15 = 25 étapes dans la fiche (47 au total), 16 = 19 étapes dans la lecture (46 au total), 17 = 7 + 22 + 17 (46 au total), 18 = un champ `catalogueId` dans les cartes. Elles seront retirées après le test.
- **Contrôle de l'app** : une opération (`details` par exemple) ne doit pas dépasser 24 étapes. Au-delà, l'app affiche « Failed a safety check ».

## Structure

```
index.json               index natif Shionami (à coller dans Avancé)
registry/importable.json même index, chemins relatifs
updates.json             flux de mise à jour (même index + format des sources)
registry/updates.json    même flux, chemins relatifs
registry/updates-62.json même flux pour les builds 62 et plus
sources/                 sources natives
preferences.json         préférences
repository.json          ancien index (format Synthetiq Player, refusé par Shionami)
catalogue.json           ancienne copie locale de l'index
modules/<slug>/          anciens modules JavaScript
packages/                anciens ZIP des modules
bundles/                 ancien bundle des 4 modules
```
