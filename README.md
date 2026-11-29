# Audit de qualité, nettoyage et analyse exploratoire de données médicales synthétiques avec Python

## 1. Présentation du projet

Ce projet personnel s'inscrit dans une démarche de reconversion professionnelle vers le métier de Data Analyst et de préparation à l'intégration de la formation Data Analyst d'OpenClassrooms.

Il vise à mettre en pratique les différentes étapes d'un projet d'analyse de données, depuis l'examen des données brutes jusqu'à l'interprétation critique des résultats.

## 2. Problématique

Comment évaluer et améliorer la qualité d'un jeu de données médicales synthétiques afin de le rendre exploitable pour une analyse statistique, tout en garantissant la cohérence, la traçabilité et la reproductibilité des traitements et en identifiant les limites des résultats obtenus ?

## 3. Jeu de données

- Source : Kaggle
- Dataset : [Synthetic Healthcare Triage Dataset](https://www.kaggle.com/datasets/rykh466/synthetic-healthcare-triage-dataset)
- Auteur : ry kh (rykh466)
- Licence des données : [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
- Format : CSV
- Nombre de lignes initiales : 3 315
- Nombre de variables initiales : 14
- Nombre de patients distincts : 2 500

Le jeu de données a été généré artificiellement afin de simuler différentes problématiques de qualité rencontrées lors du traitement de données médicales.

Le fichier brut est conservé sans modification. Le fichier nettoyé constitue une version adaptée du jeu de données original, distribuée sous la même licence.

## 4. Méthodologie

1. Importation et découverte des données.
2. Audit de qualité.
3. Nettoyage et préparation des données.
4. Validation de la qualité après traitement.
5. Analyse exploratoire et caractérisation des données.
6. Évaluation des limites de l'analyse.
7. Synthèse et conclusion.

## 5. Principaux résultats

### Qualité des données

| Indicateur | Avant traitement | Après traitement |
|---|---:|---:|
| Nombre de lignes | 3 315 | 3 250 |
| Nombre de variables | 14 | 24 |
| Consultations entièrement renseignées | 2 454 | 2 683 |
| Taux de consultations entièrement renseignées | 75,51 % | 82,55 % |
| Informations manquantes | 897 | 618 |

Les indicateurs de complétude avant et après traitement sont calculés sur un périmètre commun de 3 250 consultations, après consolidation des doublons, à partir de 11 informations de référence. Une consultation est considérée comme entièrement renseignée lorsque ces 11 informations sont disponibles.

Les traitements ont notamment permis :

- La suppression de 45 doublons exacts.
- La consolidation de 20 paires d'enregistrements complémentaires.
- L'harmonisation des catégories et des unités de mesure.
- Le regroupement des symptômes en 11 familles.
- L'imputation raisonnée de certaines informations manquantes.
- L'identification et la conservation de 36 délais d'attente atypiques.
- L'amélioration du taux de complétude de 7,05 points de pourcentage.

### Analyse exploratoire

L'analyse porte sur les 3 239 consultations enregistrées en 2025.

Elle met notamment en évidence :

- Des différences de délais d'attente selon le niveau d'urgence.
- Le rôle de la répartition des niveaux d'urgence dans les différences de délais moyens entre les services.
- Des associations entre les symptômes, les services et les niveaux d'urgence.
- Une forte atténuation de certaines corrélations après stratification par niveau d'urgence.

### Visualisations principales

#### Évolution temporelle des consultations

![Évolution quotidienne des consultations](visualisations/01_evolution_consultations.png)

La moyenne mobile sur sept jours permet de lisser les fluctuations quotidiennes et de mieux apprécier l'évolution du volume de consultations. Une seule année d'observation ne permet toutefois pas d'établir une saisonnalité.

#### Distribution des délais d'attente

![Distribution des délais d'attente](visualisations/02_distribution_delais.png)

L'identification de 36 valeurs atypiques permet de distinguer la distribution globale des délais de celle des délais non atypiques. Ces valeurs sont conservées dans le jeu de données et signalées par une variable dédiée.

#### Délais d'attente par niveau d'urgence

![Délais d'attente par niveau d'urgence](visualisations/03_delais_par_urgence.png)

Les distributions mettent en évidence des différences marquées de délais d'attente selon le niveau d'urgence. Ces différences décrivent les caractéristiques des données synthétiques étudiées.

#### Corrélations entre les variables quantitatives

![Matrice de corrélation](visualisations/04_matrice_correlation.png)

Certaines corrélations globales entre la fréquence cardiaque, la saturation en oxygène et le délai d'attente sont particulièrement marquées. L'analyse complémentaire par niveau d'urgence montre une forte atténuation de ces associations.

## 6. Limites

Les données étant synthétiques, les résultats décrivent les caractéristiques du jeu de données étudié et ne peuvent pas être généralisés à une population réelle.

Les imputations reposent sur des règles de cohérence internes et ne garantissent pas l'exactitude des informations reconstituées.

Les associations statistiques observées ne permettent pas d'établir des relations causales ni de formuler des recommandations médicales.

## 7. Technologies utilisées

| Technologie | Version |
|---|---|
| Python | 3.14.6 |
| Pandas | 3.0.3 |
| NumPy | 2.4.6 |
| Matplotlib | 3.11.0 |
| SciPy | 1.18.0 |
| Jupyter Notebook | 7.5.7 |
| IPykernel | 6.31.0 |
| uv | 0.13.10 |

## 8. Organisation du projet

```text
analyse_consultations_medicales/
├── data/
│   ├── raw_patient_visits.csv
│   └── patient_visits_clean.csv
├── notebooks/
│   ├── apprentissage_nettoyage.ipynb
│   └── analyse_consultations.ipynb
├── presentation/
├── visualisations/
├── .gitignore
├── .python-version
├── pyproject.toml
├── uv.lock
└── README.md
```

Le notebook `apprentissage_nettoyage.ipynb` retrace les premières étapes d'apprentissage et d'expérimentation.

Le notebook `analyse_consultations.ipynb` constitue le livrable principal. Il présente l'ensemble de la démarche d'analyse dans un ordre structuré et documenté.

## 9. Installation et reproductibilité

### Prérequis

Installer uv en suivant sa [documentation officielle](https://docs.astral.sh/uv/getting-started/installation/).

### Reconstitution de l'environnement

Depuis le répertoire racine du projet, exécuter :

```bash
uv python install 3.14.6
uv sync --locked
```

### Lancement du notebook

```bash
uv run jupyter notebook
```

Ouvrir le fichier `notebooks/analyse_consultations.ipynb`, puis redémarrer le noyau et exécuter l'ensemble des cellules.

Les versions des dépendances sont enregistrées dans le fichier `uv.lock`, permettant de reconstituer l'environnement de travail.

Le notebook a été réexécuté dans un environnement virtuel indépendant de l'environnement Anaconda initial.

## 10. Compétences mobilisées

- Manipulation de données avec Python et Pandas.
- Audit et évaluation de la qualité des données.
- Traitement des doublons et des valeurs manquantes.
- Normalisation et transformation des variables.
- Contrôle et validation des traitements.
- Analyse statistique descriptive et exploratoire.
- Visualisation de données.
- Interprétation critique des résultats.
- Gestion des environnements et des dépendances avec uv.
- Documentation et reproductibilité d'un projet d'analyse.

## 11. Licences

Ce projet distingue deux périmètres de licence :

- **Code Python et documentation originale du projet** : [licence MIT](LICENSE).
- **Données brutes et données nettoyées** : [licence CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Les données provenant du jeu de données Synthetic Healthcare Triage Dataset et leurs adaptations ne sont pas couvertes par la licence MIT.

Les informations relatives à leur origine, à leur attribution et aux transformations réalisées sont détaillées dans le fichier [data/LICENSE.md](data/LICENSE.md).