# VaxCast : prévoir la vaccination COVID-19 à 30 jours

Peut-on prévoir la part de la population d'un pays qui aura reçu au moins une dose dans 30 jours ? Et le Machine Learning fait-il mieux qu'une simple prolongation de la tendance ?

**[Voir le notebook sur Kaggle](https://www.kaggle.com/code/rolandkagbo/vaxcast-pr-voir-la-vaccination-covid-19-30-jrs)**

![Erreur de prévision par période](figures/graphique_4_erreurs.png)

## Résultats

Erreur absolue moyenne, en points de pourcentage de la population, chaque pays comptant autant :

| Modèle | Validation (août à déc. 2021) | Test (à partir du 15 janv. 2022) |
|---|---|---|
| Gradient boosting (meilleur modèle seul en validation) | 2,36 | 2,44 |
| Moyenne boosting + tendance (à titre indicatif) | 2,32 | 1,87 |
| Forêt aléatoire | 2,59 | 2,65 |
| Tendance des 28 derniers jours | 2,79 | 1,95 |
| Ridge | 3,65 | 2,31 |
| Persistance | 4,07 | 2,16 |

- Le Machine Learning gagne pendant la phase active des campagnes, mais **la simple tendance fait mieux sur le test** (écart de 0,49 point, IC 95 % de 0,06 à 0,95).
- Le modèle se trompe lourdement sur les pays qui n'ont rien publié depuis plus d'un mois (analyse faite après le test, sur 42 prévisions).
- Un K-means sur les courbes de 196 pays fait ressortir trois profils : rapide et élevé, plus tardif, et lent.

Scores obtenus avec scikit-learn 1.5.2. Ils varient un peu selon la version : avec la 1.10, le gradient boosting obtient 2,25 sur le test et l'écart avec la tendance n'est plus significatif.

![Profils de campagne](figures/graphique_5_profils.png)

## Méthode

- Variables calculées uniquement avec le passé, avec un test automatique qui vérifie l'absence de fuite de données.
- Validation temporelle sur trois dates d'origine, puis test sur une période plus récente.
- Évaluation seulement les jours où une valeur a été publiée.

## Lancer le projet

1. Télécharger les données : [COVID-19 World Vaccination Progress](https://www.kaggle.com/datasets/gpreda/covid-world-vaccination-progress) sur Kaggle.
2. Placer `country_vaccinations.csv` et `country_vaccinations_by_manufacturer.csv` dans `notebooks/data/`.
3. Exécuter :

```bash
pip install -r requirements.txt
cd notebooks
jupyter nbconvert --to notebook --execute --inplace vaxcast.ipynb
```

## Contenu

- `notebooks/vaxcast.ipynb` : le projet complet, étape par étape
- `resultats/previsions_30_jours.csv` : prévisions pour 199 pays
- `figures/` : graphiques principaux

## Limites

Les données s'arrêtent fin mars 2022. C'est un exercice de méthode, pas un outil de décision sanitaire. Le détail est dans la conclusion du notebook.

## Source

Our World in Data. Mathieu et al., « A global database of COVID-19 vaccinations », *Nature Human Behaviour*, 2021.
