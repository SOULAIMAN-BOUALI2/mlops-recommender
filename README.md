cat << 'EOF' > README.md
# MLOps Recommender System (MovieLens 1M)

Projet de système de recommandation de films basé sur le jeu de données **MovieLens 1M**, structuré selon les bonnes pratiques **MLOps** : séparation de la configuration et du code, *Data Lineage*, suivi d'expériences avec **MLflow** et versionnement des données avec **DVC**.

## Architecture du Projet

- `.github/workflows/` : Pipelines CI/CD GitHub Actions
- `configs/config.yaml` : Paramètres centralisés (chemins des données, hyperparamètres du modèle, configuration du serving)
- `data/raw/` : Données brutes MovieLens (ignorées par Git / suivies par DVC)
- `data/processed/` : Données nettoyées et normalisées (`ratings_clean.csv`)
- `data/features/` : Données transformées prêtes pour l'entraînement
- `models/` : Modèles sauvegardés (`recommender.pkl`, ignoré par Git) et métriques d'évaluation (`metrics.json`)
- `notebooks/` : Analyse exploratoire des données (EDA) et prototypage Jupyter
- `src/data/load_data.py` : Ingestion, nettoyage et normalisation des ratings
- `src/features/` : Ingénierie des variables (*Feature Engineering*)
- `src/models/train.py` : Entraînement du modèle baseline et tracking MLflow
- `src/serving/` : Code de déploiement de l'API d'inférence
- `src/monitoring/` : Suivi des performances et de la dérive en production
- `tests/unit/` & `tests/integration/` : Tests unitaires et d'intégration
- `.gitignore` : Exclusion des données lourdes, artefacts de modèles et environnements virtuels
- `requirements.txt` : Dépendances Python du projet
- `setup.py` : Configuration du package Python

## Prérequis

- Python 3.9+
- Git
- DVC & MLflow

## Installation

1. **Cloner le dépôt :**

   git clone https://github.com/SOULAIMAN-BOUALI2/mlops-recommender.git
   cd mlops-recommender

2. **Créer et activer l'environnement virtuel :**

   python3 -m venv .venv
   source .venv/bin/activate

3. **Installer les dépendances :**

   pip install -r requirements.txt

## Récupération des Données (MovieLens 1M)

Téléchargez et extrayez l'archive MovieLens 1M dans `data/raw/` :

   wget --no-check-certificate https://files.grouplens.org/datasets/movielens/ml-1m.zip -P data/raw/
   unzip data/raw/ml-1m.zip -d data/raw/
   rm -f data/raw/ml-1m.zip

## Exécution du Pipeline ML

1. **Étape 1 — Ingestion et nettoyage des données :**

   python src/data/load_data.py

   Génère le fichier nettoyé et normalisé `data/processed/ratings_clean.csv`.

2. **Étape 2 — Entraînement du modèle baseline et tracking MLflow :**

   python src/models/train.py

   Entraîne le modèle baseline (moyenne par film), calcule la métrique **RMSE**, sauvegarde `models/recommender.pkl` et `models/metrics.json`, et enregistre le run dans **MLflow**.

3. **Visualiser les expériences dans MLflow UI :**

   mlflow ui

   Ouvrir ensuite `http://127.0.0.1:5000` dans votre navigateur.

## Configuration

Tous les chemins de fichiers, hyperparamètres (`n_factors`, `n_epochs`, `lr_all`, `reg_all`, `seed`) et paramètres de déploiement (`host`, `port`, `threshold`) sont centralisés dans `configs/config.yaml` afin d'assurer la reproductibilité et d'éviter toute valeur codée en dur dans les scripts.
EOF