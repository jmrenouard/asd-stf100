# Téléchargements PDF

Catalogue des spécifications compilées au format PDF et des routes de
téléchargement publiées sur le portail versionné **ASD-STF100**.

## Spécifications PDF publiées

| Document | Contenu couvert | Format et moteur | Source | Licence | Téléchargement direct |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ASD-STF100_ISSUE1.pdf` | 53 règles, 8 recommandations générales, 22 catégories de noms, 4 catégories de verbes et dictionnaire contrôlé | `PDF A4`, ReportLab | `spec/*.json` | `CC-BY-SA-4.0` | [Télécharger ASD-STF100_ISSUE1.pdf](../../dist/ASD-STF100_ISSUE1.pdf) |

## Routes de téléchargement versionnées

Chaque version construite dans `site_dist/` embarque les artefacts PDF sous
le préfixe `/<version>/pdf/` et conserve le fichier servi avec le type MIME
`application/pdf`.

| Route HTTP publiée | Cible | Usage recommandé |
| :--- | :--- | :--- |
| `/latest/pdf/ASD-STF100_ISSUE1.pdf` | Dernière release SemVer publiée (redirection vers `/<tag>/pdf/`) | Référence stable pour les lecteurs et audits externes |
| `/main/pdf/ASD-STF100_ISSUE1.pdf` | Branche `main` (alias `/dev/pdf/ASD-STF100_ISSUE1.pdf`) | Aperçu continu de l'état courant du dépôt |
| `/<tag>/pdf/ASD-STF100_ISSUE1.pdf` | Snapshot immuable d'une release SemVer (ex. `/v1.0.0/pdf/`) | Traçabilité d'une version figée de la norme |

## Références et guides associés

- Options des scripts de compilation : [Commandes CLI et codes retour](cli-et-codes-retour.md)
- Procédure de compilation locale : [Générer le PDF de spécification](../02-guides-pratiques/generer-pdf-specification.md)
- Mécanisme d'embarquement versionné : [ADR-002 — Publication MkDocs versionnée sur IONOS](../04-explications/adr-002-publication-mkdocs-versionnee.md)
