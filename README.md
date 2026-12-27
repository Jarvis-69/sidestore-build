# SideStore + correctif de connexion Apple (-20970)

Build **non officiel** de [SideStore](https://github.com/SideStore/SideStore), à usage personnel, en attendant que le correctif arrive dans une version officielle. Sans lien avec l'équipe SideStore ni avec Apple.

Depuis fin décembre 2026, Apple refuse les connexions qui ne s'identifient pas comme Xcode : SideStore affiche alors l'erreur `-20970` alors que le mot de passe est bon.

## Ce que contient le build

| Élément | Version |
| --- | --- |
| SideStore, branche `develop` | [`a6cb0e7`](https://github.com/SideStore/SideStore/commit/a6cb0e7b5cbe8ab5feef2a357dc9a6bdd6ad5aa0) |
| SideSign, correctif du [PR 13](https://github.com/SideStore/SideSign/pull/13) | [`8f21547`](https://github.com/SideStore/SideSign/commit/8f2154754f7b8f3d86ece34a1afb14be4ca63c62) |
| En-tête `X-Xcode-Version` | `27.0 (27A5218g)` au lieu de `26.0 (26A242)` |

Les commits sont épinglés dans [`build-sidestore.yml`](.github/workflows/build-sidestore.yml).

## Refaire un build

1. Onglet **Actions** → **SideStore + SideSign PR 13** → **Run workflow**.
2. Une fois le build terminé, télécharger l'artifact **SideStore-pr13** en bas de la page du run.

Si le run s'arrête au bout de 15 minutes avec « not acquired by Runner », GitHub n'a pas attribué de machine : relancer.

## Quand ne plus s'en servir

Dès qu'une version officielle de SideStore intègre le correctif, revenir à celle-ci.

## Licence

SideStore est distribué sous licence AGPL-3.0. Le code source correspondant au build est celui des commits ci-dessus.
