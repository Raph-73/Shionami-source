# Shionami Source

Dépôt de modules pour Shionami (français).

## Modules inclus

| Module | Site | Type | Version |
|---|---|---|---|
| Franime | https://franime.fr | Anime (vidéo, VOSTFR / VF) | 1.0.0-beta.11 |
| Mugiwara | https://www.mugiwara-no-streaming.com | Anime (vidéo, VOSTFR / VF) | 1.0.0-beta.14 |
| Poseidon Scan | https://poseidon-scans.net | Manga (images) | 1.0.0-beta.2 |
| Sushi Scan | https://sushiscan.net | Manga (images) | 1.0.0-beta.5 |

## Ajouter le dépôt dans Shionami

Copie ce lien :

```
https://raw.githubusercontent.com/Raph-73/Shionami-source/main/repository.json
```

Dans Shionami, ouvre **Profil → Réglages → Sources → Avancé**. Colle le lien. Vérifie la liste des modules, puis installe-les. Tu peux aussi installer un seul module avec son fichier ZIP.

Lien direct du dépôt : https://github.com/Raph-73/Shionami-source

## Installation manuelle (ZIP)

- [Franime-1.0.0-beta.11.zip](https://raw.githubusercontent.com/Raph-73/Shionami-source/main/packages/Franime-1.0.0-beta.11.zip)
- [Mugiwara-1.0.0-beta.14.zip](https://raw.githubusercontent.com/Raph-73/Shionami-source/main/packages/Mugiwara-1.0.0-beta.14.zip)
- [PoseidonScan-1.0.0-beta.2.zip](https://raw.githubusercontent.com/Raph-73/Shionami-source/main/packages/PoseidonScan-1.0.0-beta.2.zip)
- [SushiScan-1.0.0-beta.5.zip](https://raw.githubusercontent.com/Raph-73/Shionami-source/main/packages/SushiScan-1.0.0-beta.5.zip)

## Structure

```
repository.json          index du dépôt (URL des paquets, SHA-256, bundle)
catalogue.json           copie locale de l'index
bundles/                 bundle avec les 4 modules
packages/                ZIP des modules (module.json + index.js)
modules/<slug>/          source non compressée de chaque module
verify-repository.cjs    vérification de l'index avant publication
```

## Vérifier avant de publier

```
node verify-repository.cjs
```

Le script vérifie le schéma, l'unicité des identités, les SHA-256, les ZIP plats et le bundle. Il ne teste pas la lecture.

## Notes

- Les identités `SP-VID-9001-FRANIME`, `SP-VID-9005-MUGIWARA`, `SP-IMG-9009-POSEIDON-SCAN` et `SP-IMG-9011-SUSHISCAN` sont des allocations privées reprises du kit. Elles ne sont pas officielles.
- Les modules ne contournent aucun compte, aucun paywall et aucun défi Cloudflare.
- Sushi Scan et FRAnime peuvent répondre par une page de contrôle Cloudflare selon la connexion.
- Utilise seulement les sources que tu as le droit d'utiliser.
