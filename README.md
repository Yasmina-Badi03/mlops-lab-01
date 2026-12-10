# MLOps Lab 01 - Churn Prediction

## Description

Ce projet présente un pipeline MLOps pour la prédiction
du churn client à l'aide de Scikit-learn et FastAPI.

## Fonctionnalités

- Entraînement et évaluation des modèles.
- Versionnement et validation des modèles.
- API REST de prédiction avec FastAPI.
- Gestion automatique du request_id.
- Journalisation des prédictions.
- Monitoring et détection du data drift.
- Rollback vers une version précédente du modèle.

## Technologies utilisées

- Python
- Pandas et NumPy
- Scikit-learn
- FastAPI et Uvicorn
- Joblib
- Git et GitFlow

## Lancement de l'API

    python -m uvicorn src.api:app --reload

## Endpoints

- GET /health : vérifier l'état de l'API.
- POST /predict : effectuer une prédiction de churn.
## Automated MLOps validation
GitFlow-based CI/CD with DVC and automated model quality gates.
