# Fondamentaux de R : Statistiques descriptives, probabilités et inférence

<!-- PORTFOLIO-HIGHLIGHTS:START -->
![R](https://img.shields.io/badge/R-R%20Markdown-276DC3?logo=r&logoColor=white) ![Stats](https://img.shields.io/badge/Probabilit%C3%A9s-Binomiale%20%7C%20Poisson%20%7C%20Chi2%20%7C%20Normale-2563EB)

## Aperçu visuel (Lois de probabilités implémentées dans le notebook)

![Lois de probabilités clés implémentées en R](images/distributions_probabilites.png)

> **Ce que ce graphique prouve :** Synthèse visuelle des quatre lois fondamentales codées dans le R Markdown (discrètes : Binomiale & Poisson ; continues : $\chi^2$ & Normale ajustée sur histogramme). **Conclusion :** Ces distributions constituent la boîte à outils de base utilisée dans les projets d'inférence (intervalles de confiance, tests du $\chi^2$ et validation de résidus).
<!-- PORTFOLIO-HIGHLIGHTS:END -->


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
