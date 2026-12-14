# Licences des composants et contenus tiers

| Composant | Usage dans TrustDiagram | Licence |
|---|---|---|
| [maxGraph](https://github.com/maxGraph/maxGraph) (`@maxgraph/core`) | Rendu et (phase 3) édition des schémas | Apache-2.0 |
| [Lucide](https://lucide.dev) (`lucide`) | Toutes les icônes de l'interface (barre, cartel, calques, boutons Éditer) et les 40 icônes des règles d'affichage | ISC |
| [elkjs](https://github.com/kieler/elkjs) | Placement automatique | EPL-2.0 |
| [svgpath](https://github.com/fontello/svgpath) | Conversion des arcs des icônes de règle en courbes (rendu identique sur tous les canevas) | MIT |
| [yaml](https://github.com/eemeli/yaml) | Lecture et réécriture du YAML | ISC |
| [Ajv](https://github.com/ajv-validator/ajv) | Validation par JSON Schema | MIT |
| [@noble/hashes](https://github.com/paulmillr/noble-hashes) | Empreintes SHA-256 | MIT |
| [Arimo](https://fonts.google.com/specimen/Arimo) (`@fontsource/arimo`) | Police embarquée dans les SVG, métriques de mesure | SIL OFL 1.1 |
| [Tinos](https://fonts.google.com/specimen/Tinos) (`@fontsource/tinos`) et [Cousine](https://fonts.google.com/specimen/Cousine) (`@fontsource/cousine`) | Polices de base serif et mono (embarquées, métriques de mesure) | SIL OFL 1.1 |
| [Kubernetes Icons Set](https://github.com/kubernetes/community/tree/main/icons) | Famille de formes `k8s.*` (39 icônes, `packages/shapes/vendor/k8s`) | Apache-2.0 (au choix avec CC-BY-4.0) — attribution : The Kubernetes Authors ; Kubernetes est une marque de The Linux Foundation |
| [Lucide](https://lucide.dev) 1.87.0 | Famille de formes `lucide.*` (2 177 icônes, `packages/shapes/src/icons/lucide.ts`) | ISC — Copyright (c) Lucide Contributors |
| [Tabler Icons](https://tabler.io/icons) 3.56.0 (`@tabler/icons`) | Famille de formes `tabler.*` (5 155 icônes en contour, `packages/shapes/src/icons/tabler.ts`) ; les logos de marques (`brand-*`) sont exclus | MIT — Copyright (c) 2020-2026 Paweł Kuna |
| [Material Symbols](https://fonts.google.com/icons) (Google) | Famille de formes `material.*` (3 924 icônes, style Outlined ; les 25 qui débordent de leur grille sont écartées, `packages/shapes/src/icons/material.ts`), téléchargées le 2026-12-11 depuis les serveurs de Google | Apache-2.0 — Google n'inclut aucun logo de tiers dans Material Symbols |
| [Icônes produits Scaleway](https://github.com/scaleway/ultraviolet) (`@ultraviolet/icons` 5.6.5) | Famille de formes `scaleway.*` (191 icônes, `packages/shapes/src/icons/scaleway.ts`) | Apache-2.0 — Copyright 2021 Scaleway. La licence ne couvre pas la marque : Scaleway est une marque de Scaleway SAS, qui ne parraine ni ne soutient TrustDiagram ; les icônes ne servent qu'à désigner les services Scaleway dans un schéma |
| [htmlparser2](https://github.com/fb55/htmlparser2) 10.1.0 | Analyse XML des SVG importés (nettoyage de `layout.icons`) | MIT — Copyright 2010, 2011, Chris Winberry |
| [entities](https://github.com/fb55/entities) 7.0.1 et 4.5.0, [domelementtype](https://github.com/fb55/domelementtype) 2.3.0, [domutils](https://github.com/fb55/domutils) 3.2.2 | Dépendances de htmlparser2 embarquées avec lui (décodage des entités XML) | BSD-2-Clause — Copyright (c) Felix Böhm ; texte de la licence dans `NOTICE` |
| [dom-serializer](https://github.com/cheeriojs/dom-serializer) 2.0.0 | Dépendance de htmlparser2 embarquée avec lui | MIT — Copyright (c) 2014 The cheeriojs contributors |
| [fflate](https://github.com/101arrowz/fflate) 0.8.3 | Décompression des ZIP d'icônes importés | MIT — Copyright (c) 2026 Arjun Barrett |
| Playwright, Vite, Vitest, tsx, opentype.js | Outillage de développement et CLI (non embarqués dans les schémas) | Apache-2.0 / MIT |

**Icônes importées** : les icônes qu'un utilisateur importe (par exemple le pack AWS qu'il a téléchargé) sont fournies par lui, sous les conditions de leur éditeur. TrustDiagram ne les inclut pas, ne les redistribue pas et ne les envoie nulle part : elles restent dans le navigateur ou le dossier du plugin de l'utilisateur, et dans les blocs de ses propres schémas.

## Contenus volontairement exclus

- **draw.io (jgraph/drawio)** : aucune icône, aucun stencil, aucune forme (`stencils`, `Shapes.js`, `shapes/*.js`, `img/lib/*`) n'est repris, converti ou retracé. Leur [licence](https://github.com/jgraph/drawio/blob/dev/src/main/webapp/stencils/LICENSE) interdit leur usage, même sous forme dérivée, dans les produits Atlassian ou l'écosystème Marketplace — or TrustDiagram comporte une app Confluence (Forge). Toutes les formes `general`, `c4`, `uml` et `network` sont dessinées de zéro.
- **Icônes AWS, Azure, GCP** : non incluses (décision du 2026-11-10, confirmée le 2026-12-11). AWS ne licencie pas ses contenus pour les publications de tiers et interdit la sous-licence ; Microsoft limite la diffusion aux schémas et documents sauf autorisation écrite. Réponse écrite d'Amazon Legal (2026-12-12) : AWS n'autorise pas l'intégration de ses icônes, régulièrement mises à jour ; chaque utilisateur doit télécharger lui-même le pack à jour sur aws.amazon.com/architecture/icons. Les mentions d'AWS en texte, factuelles et non trompeuses, sont acceptées (section 13 des AWS Trademark Guidelines).
- **Logos de produits et de projets** (Red Hat, OpenShift, Apache, PostgreSQL, projets de la CNCF, Simple Icons, Devicon, logos `brand-*` de Tabler) : leurs règles de marque demandent une autorisation écrite pour un usage dans un produit, même quand le fichier est sous licence libre.
