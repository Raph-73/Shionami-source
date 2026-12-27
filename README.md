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

| Source | Site | Type |
|---|---|---|
| Poseidon Scans | https://poseidon-scans.net | Manga (chapitres) |
| Sushi Scan | https://sushiscan.net | Manga (chapitres) |

Mugiwara et Franime ne sont pas encore inclus. Leurs lecteurs vidéo (ansembed, voembed, uqload, watch2) demandent du code JavaScript que le format déclaratif Shionami n'accepte pas. Ils restent dans le dépôt sous l'ancien format (`modules/`, `packages/`, `repository.json`), qui n'est pas lisible par Shionami.

## Structure

```
index.json               index natif Shionami (à coller dans Avancé)
registry/importable.json même index, chemins relatifs
sources/                 sources natives (books.poseidon-scans.json, books.sushiscan.json)
preferences.json         préférences (vide)
repository.json          ancien index (format Synthetiq Player, refusé par Shionami)
catalogue.json           ancienne copie locale de l'index
modules/<slug>/          anciens modules JavaScript
packages/                anciens ZIP des modules
bundles/                 ancien bundle des 4 modules
```
