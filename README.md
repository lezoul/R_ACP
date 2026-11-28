# Analyse en composantes principales (ACP) avec R : jeu de données Decathlon

ACP normée sur les performances de 41 décathloniens (Décastar et Jeux olympiques d'Athènes 2004), réalisée avec **FactoMineR** et **factoextra**.

## Rapport

- Rapport HTML en ligne : [Atelier pratique : Analyse en composantes principales (ACP) avec R](https://lezoul.github.io/R_ACP/)
- Code source R Markdown : `atelier_acp_decathlon.Rmd`

## Contenu de l'analyse

| Atelier | Problématique métier |
|---|---|
| 1 | Exploration des données, justification de l'ACP normée, choix du nombre de composantes |
| 2 | Profils d'athlètes similaires et atypiques (coordonnées, contributions, cos²) |
| 3 | Relations entre les dix épreuves (cercle des corrélations, axes 3 et 4) |
| 4 | Lien entre les dimensions et la performance (`Rank`, `Points`) |
| 5 | Comparaison des compétitions (`Competition`, barycentres, v.test) |
| 6 | Synthèse, limites et recommandations à une fédération sportive |

## Principaux résultats

- 4 composantes retenues (critère de Kaiser), soit 74,7 % de la variance ; le plan 1-2 en conserve 50,1 %.
- **Axe 1** : performance globale portée par la vitesse et l'explosivité (100 m, 110 m haies, longueur, 400 m), corrélé à 0,96 avec le total de points.
- **Axe 2** : puissance de lancer (poids, disque) opposée à l'endurance (400 m, 1500 m).
- **Axes 3 et 4** : épreuves techniques et d'endurance (perche, 1500 m, javelot).
- Pas de différence de profil significative entre les deux compétitions (|v.test| < 2).

## Reproduire l'analyse

```r
install.packages(c("FactoMineR", "factoextra", "ggplot2", "dplyr",
                   "corrplot", "knitr", "gridExtra", "rmarkdown"))
rmarkdown::render("atelier_acp_decathlon.Rmd", output_file = "index.html")
```

## Outils

R, R Markdown, FactoMineR, factoextra, ggplot2, dplyr, corrplot, knitr.

## Auteur

Yacine Lezoul, Science des données appliquées, Collège La Cité (Ottawa)
GitHub : [github.com/lezoul](https://github.com/lezoul)
