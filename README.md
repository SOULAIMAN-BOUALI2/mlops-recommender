# MLOps Recommender System (MovieLens 1M)

Projet de système de recommandation de films basé sur le jeu de données **MovieLens 1M**, structuré selon les bonnes pratiques **MLOps** (séparation configuration/code, *Data Lineage*, suivi d'expériences avec **MLflow** et versionnement des données avec **DVC**)[cite: 49, 50].

## Architecture du Projet

```text
mlops-recommender/
├── .github/workflows/       # Pipelines CI/CD GitHub Actions
├── configs/
│   └── config.yaml          # Paramètres centralisés (données, modèle, serving)
├── data/
│   ├── raw/                 # Données brutes MovieLens (ignorées par Git / suivies par DVC)
│   ├── processed/           # Données nettoyées et normalisées
│   └── features/            # Données transformées prêtes pour l'entraînement
├── models/
│   ├── recommender.pkl      # Modèle sauvegardé (ignoré par Git)
│   └── metrics.json         # Métriques d'évaluation (RMSE)
├── notebooks/               # Analyse exploratoire (EDA) et prototypage
├── src/
│   ├── data/
│   │   └── load_data.py     # Ingestion, nettoyage et normalisation des ratings
│   ├── features/            # Feature engineering
│   ├── models/
│   │   └── train.py         # Entraînement baseline et tracking MLflow
│   ├── serving/             # API d'inférence
│   └── monitoring/          # Suivi des performances en production
├── tests/
│   ├── unit/                # Tests unitaires
│   └── integration/         # Tests d'intégration
├── .gitignore
├── requirements.txt
├── setup.py
└── README.md