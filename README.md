# formation_github

Support de formation consacré à **GitHub comme outil de reproductibilité, de collaboration et de science ouverte**.

Cette formation s'inscrit dans le programme **PSF CREONS** de l'UMI SOURCE. Elle est pensée pour un public de doctorant·es, chercheur·ses et collègues amené·es à retransmettre localement les pratiques présentées.

## Objectif général

Montrer que GitHub n'est pas une fin en soi, mais un support concret pour rendre un travail de recherche ou de formation plus :

- traçable ;
- documenté ;
- collaboratif ;
- partageable ;
- reproductible ;
- transmissible.

## Éléments principaux

- [index.qmd](index.qmd) : source principale de la présentation Quarto Reveal.js
- [docs/index.html](docs/index.html) : rendu HTML attendu pour GitHub Pages
- [documentation/01_sources](documentation/01_sources) : sources et contexte du programme
- [documentation/02_planning](documentation/02_planning) : cadrage pédagogique et checklist
- [handouts](handouts) : fiche exercice et fiche mémo
- [assets/images](assets/images) : images, logos et sources visuelles
- [slides](slides) : copies de travail ou archives éventuelles

## Rendu

Depuis la racine du projet :

```bash
quarto render
```

Le rendu est généré dans :

- [docs/index.html](docs/index.html)

## Publication GitHub Pages

Configuration recommandée du dépôt GitHub :

- source : branche `main`
- dossier publié : `/docs`
- fichier attendu : `docs/index.html`

Le fichier [docs/.nojekyll](docs/.nojekyll) est présent pour éviter un traitement Jekyll inutile.

## Format pédagogique

Version complète : **2h30 à 3h**.

Version transmissible courte : **2h**, avec un scénario simplifié prévu dans la présentation.

## Manipulations prévues

Les manipulations pratiques portent sur :

- l'exploration d'un dépôt existant ;
- la création ou l'utilisation d'un dépôt de démonstration ;
- la modification d'un fichier Markdown ;
- la rédaction d'un message de commit explicite ;
- la lecture de l'historique ;
- l'amélioration d'un `README` ;
- l'ouverture d'une issue ;
- l'identification d'une licence adaptée ou des raisons de différer ce choix.

## Fiches distribuables

- [handouts/fiche_exercice.md](handouts/fiche_exercice.md)
- [handouts/fiche_memo.md](handouts/fiche_memo.md)
- [handouts/fiche_licences.md](handouts/fiche_licences.md)

## Thème Quarto

Le support utilise Quarto + Reveal.js avec le thème :

- `grantmcdermott/quarto-revealjs-clean`
