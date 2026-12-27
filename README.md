# SideStore + correctif de connexion Apple (-20970 et -29004)

Build **non officiel** de [SideStore](https://github.com/SideStore/SideStore), à usage personnel, en attendant une version officielle corrigée. Sans lien avec l'équipe SideStore ni avec Apple.

Depuis fin décembre 2026, Apple bloque la connexion de SideStore de deux façons :

- `-20970` : la connexion ne s'identifie pas comme Xcode. Le mot de passe est pourtant bon.
- `-29004` : Apple refuse le faux Mac que SideStore présente (l'« identité anisette »), et ne revient pas sur ce refus.

## Ce que contient le build

| Élément | Version |
| --- | --- |
| SideStore, branche `develop` | [`a6cb0e7`](https://github.com/SideStore/SideStore/commit/a6cb0e7b5cbe8ab5feef2a357dc9a6bdd6ad5aa0) |
| SideSign, correctif du [PR 13](https://github.com/SideStore/SideSign/pull/13) (fermé sans être fusionné) | [`8f21547`](https://github.com/SideStore/SideSign/commit/8f2154754f7b8f3d86ece34a1afb14be4ca63c62) |
| Faux Mac présenté à Apple | le même que [iloader](https://github.com/nab138/iloader) 2.4.8, à l'enregistrement comme à la connexion |
| Identité refusée (`-29004`) | remplacée automatiquement, jusqu'à 20 essais par connexion |
| Réglages anisette | On-Device Anisette coupé (origine probable de `-45063`), serveur jkcoxson et identité neuve, posés au premier lancement si aucun compte n'est connecté |

Les commits et les modifications sont dans [`build-sidestore.yml`](.github/workflows/build-sidestore.yml).

## Refaire un build

1. Onglet **Actions** → **SideStore + SideSign PR 13 v3** → **Run workflow**.
2. Une fois le build terminé, télécharger l'artifact **SideStore-pr13-v3** en bas de la page du run.

Si le run s'arrête au bout de 15 minutes avec « not acquired by Runner », GitHub n'a pas attribué de machine : relancer.

## Quand ne plus s'en servir

Dès qu'une version officielle de SideStore corrige ces deux erreurs, revenir à celle-ci.

## Licence

SideStore est distribué sous licence AGPL-3.0. Le code source correspondant au build est celui des commits ci-dessus, avec les patchs contenus dans `build-sidestore.yml`.
