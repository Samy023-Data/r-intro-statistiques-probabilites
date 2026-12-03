# Fondamentaux de R : Statistiques descriptives, probabilités et inférence

Document **R Markdown** reproductible couvrant les bases essentielles de la programmation statistique en **R**, des structures de données jusqu'aux tests d'hypothèses et au calcul matriciel.

## Contenu du notebook

1. **Variables et environnement** : opérations de base, affectation et gestion de la mémoire.
2. **Vecteurs et vectorisation** : création, tri, recyclage, indexation et loi binomiale calculée manuellement.
3. **Structures de données (`data.frame`)** : filtrage, agrégations (`tapply`, `table`) sur le jeu `MASS::cabbages`.
4. **Fonctions de probabilités natives** : lois de Poisson, du $\chi^2$, binomiale et normale (`d*`, `p*`, `q*`, `r*`).
5. **Visualisations graphiques** : graphiques multiples, histogramme avec densité gaussienne ajustée et boîtes à moustaches (`cabbages`, `chem`).
6. **Import / Export** : fichiers texte délimités et sauvegarde binaire `.RData`.
7. **Inférence statistique (`MASS::crabs`)** : test de normalité de Shapiro-Wilk, intervalles de confiance à 90 % et 95 %, tests de Student unilatéral et bilatéral.
8. **Programmation de fonctions et algèbre matricielle** : courbe logistique (sigmoïde), produit matriciel, inversion (`solve`) et `apply`.

## Structure du dépôt

```text
r-intro-statistiques-probabilites/
├── analyse_r_fondamentaux.Rmd  # Document R Markdown principal (autonome)
├── .gitignore                  # Ignore les fichiers générés (.html, .pdf, .RData, outputs/)
└── README.md
```

## Exécution et compilation

Aucune donnée externe n'est requise : les jeux de données utilisés (`cabbages`, `chem`, `crabs`) proviennent du package `MASS`, inclus par défaut dans R.

### Depuis RStudio
1. Ouvrir `analyse_r_fondamentaux.Rmd`.
2. Cliquer sur **Knit** (`Knit to HTML` ou `Knit to PDF`).

### En ligne de commande
```r
install.packages("rmarkdown") # si non installé
rmarkdown::render("analyse_r_fondamentaux.Rmd", output_format = "html_document")
```

## Technologies utilisées

- **R** (base R + `MASS`)
- **R Markdown / knitr**
