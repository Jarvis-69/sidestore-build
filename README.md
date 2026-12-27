# SideStore + correctif de connexion Apple (-20970)

Build **non officiel** de [SideStore](https://github.com/SideStore/SideStore), à usage personnel, en attendant que le correctif arrive dans une version officielle. Sans lien avec l'équipe SideStore ni avec Apple.

Depuis fin décembre 2026, Apple refuse les connexions qui ne s'identifient pas comme Xcode : SideStore affiche alors l'erreur `-20970` alors que le mot de passe est bon.

**Testé le 27 décembre 2026 : la connexion à l'Apple ID fonctionne sur iPhone avec ce build.**

## Ce que contient le build

| Élément | Version |
| --- | --- |
| Version affichée dans SideStore | `0.7.0-pr.13+8f21547` |
| SideStore, branche `develop` | [`a6cb0e7`](https://github.com/SideStore/SideStore/commit/a6cb0e7b5cbe8ab5feef2a357dc9a6bdd6ad5aa0) |
| SideSign, correctif du [PR 13](https://github.com/SideStore/SideSign/pull/13) (fermé sans être fusionné) | [`8f21547`](https://github.com/SideStore/SideSign/commit/8f2154754f7b8f3d86ece34a1afb14be4ca63c62) |
| En-tête `X-Xcode-Version` | `27.0 (27A5218g)` au lieu de `26.0 (26A242)` |

Les commits sont épinglés dans [`build-sidestore.yml`](.github/workflows/build-sidestore.yml).

## Télécharger le build testé

Artifact **SideStore-pr13** en bas de [ce run](https://github.com/Jarvis-69/sidestore-build/actions/runs/52036740005), disponible jusqu'au 10 janvier 2027. Les runs plus récents contiennent les variantes v2 et v3.

SHA-256 de `SideStore.ipa` : `3fe24720cbf45e7934359178d2dc05625826399244298b2a726a3da79396dc7c`

## Refaire un build

1. Onglet **Actions** → **SideStore + SideSign PR 13** → **Run workflow**.
2. Une fois le build terminé, télécharger l'artifact **SideStore-pr13** en bas de la page du run.

Si le run s'arrête au bout de 15 minutes avec « not acquired by Runner », GitHub n'a pas attribué de machine : relancer.

## Si `-29004` s'affiche

Apple a refusé le faux Mac que SideStore lui présente (l'« identité anisette »), pas le mot de passe. C'est arrivé avec ce build avant que la connexion finisse par passer.

Deux variantes qui remplacent automatiquement l'identité refusée restent dans l'historique : [v2](https://github.com/Jarvis-69/sidestore-build/commit/213f3f1217604b8de1f077a73ae694a751b09447) et [v3](https://github.com/Jarvis-69/sidestore-build/commit/1ad1b0499269f7efb2a1da0abe070bff6860f6e5). Elles compilent, mais aucune connexion n'a été confirmée avec elles.

## Quand ne plus s'en servir

Dès qu'une version officielle de SideStore intègre le correctif, revenir à celle-ci.

## Licence

SideStore est distribué sous licence AGPL-3.0. Le code source correspondant au build est celui des commits ci-dessus.
