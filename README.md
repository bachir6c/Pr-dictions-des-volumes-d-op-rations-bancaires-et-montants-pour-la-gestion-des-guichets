#  Prévision des Flux de Caisse — Banque de l'Habitat du Sénégal

Système de prévision des flux de caisse (montants et nombre de transactions) développé lors d'un stage Data Scientist à la Banque de l'Habitat du Sénégal (sept. – déc. 2025).

---

##  Contexte

La BHS gère un réseau de **26 agences** réparties sur tout le Sénégal. Les équipes de gestion faisaient face à des ruptures de liquidité difficiles à anticiper, dues à la forte volatilité des flux de retraits et de versements selon les agences et les périodes.

L'objectif du projet : **prévoir automatiquement les flux de caisse** (montants et nombre d'opérations) pour chaque agence, sur un horizon de plusieurs mois, afin d'optimiser la gestion stratégique du réseau.

---

##  Structure du projet
```
├── PredictionMontant.ipynb     # Prévision des montants de transactions par agence
├── PredictionNombre.ipynb      # Prévision du nombre de retraits et versements
└── README.md
```

---

##  Approche

### Prévision du nombre de transactions (`PredictionNombre.ipynb`)

Données : **1 716 jours** d'historique (jan. 2020 – nov. 2025), avec séparation train/test temporelle stricte.

| Split | Période | Taille |
|-------|---------|--------|
| Train | jan. 2020 – sept. 2024 | 1 372 échantillons |
| Test | oct. 2024 – nov. 2025 | 344 échantillons |

Approche **Ensemble multi-modèles** :
- Random Forest
- XGBoost
- Prophet (Facebook)
- ARIMA (statsmodels)
- Classifieur Random Forest pour sélection dynamique du meilleur modèle

**Résultats sur le jeu de test :**

| Métrique | Retraits | Versements |
|----------|----------|------------|
| R² | **0.875** | 0.729 |
| RMSE | 471 opérations | 131 opérations |
| MAE | 326 opérations | 88 opérations |
| Marge CI (+/-) | 322 opérations | 105 opérations |

Prédictions futures générées jusqu'au **23 mai 2026**.

---

### Prévision des montants (`PredictionMontant.ipynb`)

Pipeline complet de backtesting sur l'année 2025, avec prédiction agence par agence.

- Preprocessing : **7 361 lignes**, **26 caisses**
- Features : calendrier, jours fériés sénégalais, lags, statistiques glissantes
- Modèles : Random Forest, Gradient Boosting, Prophet
- Backtesting strict : train jusqu'au 31/12/2024, validation à partir du 01/01/2025

**Déploiement en production :** 2 472 lignes insérées via MERGE SQL dans la base de données de la banque, couvrant les prévisions du **06/01/2025 au 16/11/2026**.

---

##  Stack technique

| Catégorie | Outils |
|-----------|--------|
| Langage | Python 3 |
| Manipulation des données | Pandas, NumPy |
| Machine Learning | Scikit-learn (Random Forest, Gradient Boosting) |
| Boosting | XGBoost |
| Séries temporelles | Prophet (Facebook), statsmodels (ARIMA, décomposition saisonnière) |
| Base de données | SQL Server (pyodbc, SQLAlchemy) — MERGE / UPSERT |
| Visualisation | Matplotlib |

---

##  Points clés

- **Séries temporelles complexes** : forte saisonnalité hebdomadaire et mensuelle, volatilité inter-agences très hétérogène
- **Approche hybride** : combinaison d'un classifieur (choix du meilleur modèle par période) et d'un régresseur pour les versements
- **Déploiement réel** : les prédictions sont intégrées en base de données et utilisées par les équipes de gestion du réseau
- **Intervalles de confiance** ajustés pour chaque flux afin de borner les décisions opérationnelles

---

##  Auteur

**Mouhamed Bachir CISSE**
Apprenti Ingénieur Data Scientist — Polytech Lyon (MAM, promo 2027)
[LinkedIn](https://www.linkedin.com/in/mouhamed-bachir-cisse-45b871310) | [GitHub](https://github.com/bachir6c)

> Stage réalisé à la Banque de l'Habitat du Sénégal, Dakar — sept 2025. à déc. 2026.
> Les données utilisées sont confidentielles et ne sont pas incluses dans ce dépôt.
