# AutoHall - Système Intelligent de Prévision des Ventes et Optimisation des Stocks

**Système de prévision des ventes automobiles et d'optimisation des stocks de véhicules et pièces de rechange avec Machine Learning**

---

## 📋 Table des matières

- [À propos du projet](#à-propos-du-projet)
- [Caractéristiques principales](#caractéristiques-principales)
- [Architecture du projet](#architecture-du-projet)
- [Phases du projet](#phases-du-projet)
- [Prérequis](#prérequis)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Structure du répertoire](#structure-du-répertoire)
- [Technologies utilisées](#technologies-utilisées)
- [Modèles de Machine Learning](#modèles-de-machine-learning)
- [Résultats et performances](#résultats-et-performances)
- [Dashboards et visualisations](#dashboards-et-visualisations)
- [Auteur](#auteur)
- [Licence](#licence)

---

## À propos du projet

Ce projet a été réalisé dans le cadre d'un stage de fin d'études au sein de la concession automobile **Auto Hall**. L'objectif est de créer une solution complète de **data et pilotage** couvrant quatre domaines clés de l'activité d'une concession automobile :

- 🚗 **Vente de véhicules**
- 📦 **Gestion du stock de véhicules**
- 🔧 **Gestion des pièces détachées**
- 🛠️ **Service après-vente (SAV)**

La solution intègre une chaîne complète de **traitement de données**, de **modélisation prédictive** et de **restitution visuelle** sous forme de dashboards interactifs.

**Durée** : Du 01/07/2026 au 31/08/2026

**Encadrants** :
- Tuteur entreprise : Mohamed ZOUBAIR (Auto Hall)
- Tutrice EMSI : Loubna BOUHSAIEN

---

## Caractéristiques principales

✅ **Consolidation de données** : Fusion de plusieurs sources hétérogènes en une base unique
✅ **Nettoyage et validation** : Processus rigoureux de qualité des données
✅ **Analyse exploratoire** : EDA complète avec 13 visualisations pertinentes
✅ **Prévision des ventes** : Modèles ML optimisés pour prévoir les ventes mensuelles
✅ **Optimisation des stocks** : Recommandations pour minimiser les surcoûts
✅ **Dashboard interactif** : Interface Streamlit pour l'exploration en temps réel
✅ **Simulateur** : Outil HTML pour tester des scénarios d'optimisation
✅ **Rapports détaillés** : Documentation complète de chaque phase

---

## Architecture du projet

```
┌─────────────────────────────────────────────────────────────┐
│                    Données Brutes (Multi-sources)           │
│        (Ventes, Détails véhicules, Pièces, SAV)            │
└──────────────────────────┬──────────────────────────────────┘
                           │
                      [Phase 1-2]
                    Consolidation & ETL
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    Base de données unitaire                 │
│                  (Dataset consolidated)                      │
└──────────────────────────┬──────────────────────────────────┘
                           │
                      [Phase 3]
                   Nettoyage des données
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                   Dataset Propre & Validé                   │
└──────────────────────────┬──────────────────────────────────┘
                           │
                      [Phase 4]
                  Analyse Exploratoire
                           │
┌──────────────────────────▼──────────────────────────────────┐
│            Insights métier & Visualisations                 │
│              (13 charts analytiques)                         │
└──────────────────────────┬──────────────────────────────────┘
                           │
                      [Phase 5]
              Modélisation & Prévisions ML
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
    [Modèles]         [API Flask]        [App Streamlit]
    Pickle/.json      Backend ML         Frontend Interactif
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
                      [Phase 6]
                Dashboards & Simulateurs
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   [Dashboard]         [Simulateur]      [Rapports]
   HTML/CSS/JS        HTML Interactif    PDF + Markdown
        │                  │                  │
        └──────────────────┴──────────────────┘
```

---

## Phases du projet

### Phase 1 : Cahier des charges et processus métier
- **Objectif** : Définir les besoins et la portée du projet
- **Livrables** :
  - Cahier des charges détaillé
  - Diagramme du processus métier
- **Fichiers** : `phase-1/Cahier_des_charges_Phase1.docx`, `Diagramme_processus_metier.png`

### Phase 2 : Consolidation et intégration de données
- **Objectif** : Fusionner plusieurs sources hétérogènes en une base unitaire
- **Sources** : Données de ventes, détails véhicules, pièces de rechange, SAV
- **Livrables** :
  - Script d'ETL Python
  - Rapport de qualité des données
- **Fichiers** : `Phase-2_Base_de_donnees_propre/phase2_consolidation.py`

### Phase 3 : Nettoyage et validation des données
- **Objectif** : Assurer la qualité et la cohérence du dataset
- **Actions** :
  - Suppression des doublons
  - Traitement des valeurs manquantes
  - Normalisation et standardisation
  - Validation statistique des sources
- **Livrables** :
  - Script de nettoyage
  - Rapport détaillé du nettoyage
  - Dataset finalisé
- **Fichiers** : `Phase-3_Dataset_final/phase3_nettoyage.py`, `rapport_nettoyage.md`

### Phase 4 : Analyse Exploratoire des Données (EDA)
- **Objectif** : Extraire des insights métier et identifier les patterns
- **Visualisations** (13 charts) :
  - Top modèles les plus vendus
  - Évolution mensuelle des ventes
  - Ventes par saison
  - Distribution par agence
  - Durée d'occupation des stocks
  - Consommation de pièces
  - Corrélations prix/kilométrage
- **Livrables** :
  - Rapport analytique HTML interactif
  - 13 graphiques PNG optimisés
  - Script d'analyse Python
- **Fichiers** : `Phase-4_Analyse_exploratoire/rapport_analyse_exploratoire.html`

### Phase 5 : Modélisation et Prévisions ML
- **Objectif** : Construire des modèles prédictifs pour ventes et stocks
- **Approches** :
  - Regression models (Linear, Ridge, Lasso)
  - Time series forecasting
  - Ensemble methods
  - Hyperparameter optimization
- **Livrables** :
  - Modèles entrainés et sérialisés
  - Notebook Jupyter avec expérimentations
  - API Flask pour prédictions
  - Application Streamlit interactive
- **Fichiers** :
  - `Phase-5_v3_Prevision_Ventes_Stock/modele_prevision_ventes_v3_optimise.pkl`
  - `Phase-5_v3_Prevision_Ventes_Stock/Phase5_v3_Prevision_Ventes_Stock_optimise.ipynb`
  - `Phase-5_v3_Prevision_Ventes_Stock/AutoHall_Flask_Streamlit_v2/`

### Phase 6 : Dashboards et Simulateurs
- **Objectif** : Restituer les résultats de manière visuelle et interactive
- **Composants** :
  - Dashboard principal (HTML/CSS/JS)
  - Simulateur de stocks (HTML/CSS/JS)
  - Optimisation en temps réel
- **Livrables** :
  - Dashboard HTML 5-pages
  - Simulateur interactif
  - Documentation technique
- **Fichiers** : `Simulateur_Stocks_AutoHall/`

---

## Prérequis

### Requis minimum

- **Python** : 3.8+
- **Git** : Pour la gestion de version
- **Navigateur moderne** : Pour les dashboards HTML

### Dépendances Python

```bash
# Backend ML & Data Processing
pandas>=1.3.0
numpy>=1.21.0
scikit-learn>=0.24.0
statsmodels>=0.13.0
joblib>=1.0.0

# Visualisation et analyse
matplotlib>=3.4.0
seaborn>=0.11.0
plotly>=5.0.0

# API Web
flask>=2.0.0
flask-cors>=3.0.0

# Frontend
streamlit>=1.0.0

# Utilitaires
python-dotenv>=0.19.0
requests>=2.26.0
```

---

## Installation

### 1. Cloner le repository

```bash
git clone https://github.com/votre-org/autohall-ml.git
cd autohall-ml
```

### 2. Créer un environnement virtuel

```bash
# Linux / macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Installer les dépendances

```bash
# Dépendances générales
pip install -r requirements.txt

# Backend (Flask)
pip install -r Phase-5_v3_Prevision_Ventes_Stock/AutoHall_Flask_Streamlit_v2/flask_streamlit/backend/requirements.txt

# Frontend (Streamlit)
pip install -r Phase-5_v3_Prevision_Ventes_Stock/AutoHall_Flask_Streamlit_v2/flask_streamlit/frontend/requirements.txt
```

### 4. Préparer les données

```bash
# Extraire les archives de données
unzip -d data/ Dataset.zip
unzip -d data/ Phase-3_Dataset_final.zip
```

---

## Utilisation

### Lancer l'application Streamlit (Interface principale)

```bash
cd Phase-5_v3_Prevision_Ventes_Stock/AutoHall_Flask_Streamlit_v2/flask_streamlit

streamlit run frontend/streamlit_app.py
```

L'application sera accessible à : `http://localhost:8501`

### Lancer l'API Flask (Backend)

```bash
cd Phase-5_v3_Prevision_Ventes_Stock/AutoHall_Flask_Streamlit_v2/flask_streamlit

python backend/api.py
```

L'API sera accessible à : `http://localhost:5000`

### Ouvrir les Dashboards HTML

```bash
# Dashboard principal
open Simulateur_Stocks_AutoHall/Phase6_Dashboard_AutoHall.html

# Simulateur de stocks
open Simulateur_Stocks_AutoHall/Simulateur_Stocks_AutoHall.html
```

### Exécuter les analyses (Notebooks Jupyter)

```bash
# Installation de Jupyter
pip install jupyter

# Lancer Jupyter
jupyter notebook

# Ouvrir et exécuter :
# - Phase-5_v3_Prevision_Ventes_Stock/Phase5_v3_Prevision_Ventes_Stock_optimise.ipynb
```

### Reproduire les analyses

```bash
# Phase 2 : Consolidation
python Phase-2_Base_de_donnees_propre/phase2_consolidation.py

# Phase 3 : Nettoyage
python Phase-3_Dataset_final/phase3_nettoyage.py

# Phase 4 : Analyse Exploratoire
python Phase-4_Analyse_exploratoire/phase4_analyse_exploratoire.py

# Phase 5 : Modélisation
python Phase-5_v3_Prevision_Ventes_Stock/Phase-5_v3_Prevision_Ventes_Stock/build_phase5_v3_notebook.py
```

---

## Structure du répertoire

```
autohall-ml/
├── README.md                          # Ce fichier
├── requirements.txt                   # Dépendances Python principales
│
├── Dataset/                           # Données brutes (multi-sources)
│   ├── 1-car-sales.zip               # Données de ventes
│   ├── 2-car-detail.zip              # Détails des véhicules
│   ├── 3-Auto-Sales.zip              # Historique Auto Hall
│   └── files.zip                     # Données diverses
│
├── Phase-1_Cahier_des_charges/
│   ├── Cahier_des_charges_Phase1.docx
│   └── Diagramme_processus_metier.png
│
├── Phase-2_Base_de_donnees_propre/
│   ├── phase2_consolidation.py        # Script ETL
│   └── rapport_qualite_donnees.md     # Rapport de qualité
│
├── Phase-3_Dataset_final/
│   ├── phase3_nettoyage.py            # Script de nettoyage
│   ├── rapport_nettoyage.md           # Rapport de nettoyage
│   └── Phase-3-Rapport-de-nettoyage.pdf
│
├── Phase-4_Analyse_exploratoire/
│   ├── phase4_analyse_exploratoire.py # Script EDA
│   ├── rapport_analyse_exploratoire.html
│   └── charts/                        # 13 visualisations
│       ├── 01_top_modeles.png
│       ├── 02_evolution_mensuelle.png
│       ├── 03_ventes_par_saison.png
│       ├── 04_ventes_par_agence.png
│       ├── 05_heatmap_agence_mois.png
│       ├── 06_histogramme_duree_stock.png
│       ├── 07_top_duree_stock.png
│       ├── 08_duree_stock_par_marque.png
│       ├── 09_top_pieces_consommees.png
│       ├── 10_consommation_par_categorie.png
│       ├── 11_histogramme_prix_vente.png
│       ├── 12_heatmap_correlation_vehicules.png
│       └── 13_correlation_prix_km.png
│
├── Phase-5_v3_Prevision_Ventes_Stock/
│   ├── Phase-5_v3_Prevision_Ventes_Stock/
│   │   ├── build_phase5_v3_notebook.py
│   │   ├── modele_prevision_ventes_v3.pkl
│   │   ├── modele_prevision_ventes_v3_optimise.pkl
│   │   ├── Phase5_v3_Prevision_Ventes_Stock.ipynb
│   │   ├── Phase5_v3_Prevision_Ventes_Stock_optimise.ipynb
│   │   ├── rapport_phase5_v3.md
│   │   ├── previsions_ventes_2020_H2.csv
│   │   └── stock_opt_pieces.csv
│   │
│   └── AutoHall_Flask_Streamlit_v2/
│       ├── explication.txt
│       ├── README.md
│       ├── flask_streamlit/
│       │   ├── backend/
│       │   │   ├── api.py             # API Flask REST
│       │   │   ├── requirements.txt
│       │   │   ├── modele_v3.json     # Modèle sérialisé
│       │   │   └── historique_ventes_mensuelles.csv
│       │   │
│       │   └── frontend/
│       │       ├── streamlit_app.py   # Application Streamlit
│       │       └── requirements.txt
│       │
│       └── run modele in terminal.txt
│
├── Simulateur_Stocks_AutoHall/
│   ├── Phase6_Dashboard_AutoHall.html
│   ├── Simulateur_Stocks_AutoHall.html
│   └── explication.txt
│
├── Rapport.pdf                        # Rapport complet (89 pages)
└── docs/                              # Documentation supplémentaire
    ├── ARCHITECTURE.md                # Vue technique détaillée
    ├── API_DOCUMENTATION.md           # Endpoints REST
    └── INSTALLATION_DETAILED.md       # Guide d'installation avancé
```

---

## Technologies utilisées

### Data Science & Machine Learning
- **pandas** : Manipulation et transformation de données
- **NumPy** : Calculs numériques et algèbre linéaire
- **scikit-learn** : Algorithmes ML (régression, clustering, etc.)
- **statsmodels** : Analyses statistiques avancées
- **joblib** : Sérialisation des modèles

### Visualisation & BI
- **Matplotlib** : Visualisations statiques
- **Seaborn** : Visualisations statistiques avancées
- **Plotly** : Graphiques interactifs
- **Streamlit** : Framework pour dashboards interactifs
- **HTML/CSS/JavaScript** : Dashboards et simulateurs

### Backend & API
- **Flask** : Framework web léger
- **Flask-CORS** : Gestion des requêtes cross-origin

### Données & ETL
- **Python** : Langage principal
- **SQL/Database** : Intégration données (si applicable)
- **CSV** : Formats d'échange

### Environnement de développement
- **Jupyter Notebook** : Prototypage et exploration
- **Git** : Contrôle de version
- **Python 3.8+** : Version runtime

---

## Modèles de Machine Learning

### Modèle de Prévision des Ventes

**Type** : Regression / Time Series Forecasting

**Caractéristiques** :
- Variables d'entrée : Données historiques de ventes, saisonnalité, tendances
- Variable cible : Ventes mensuelles

**Modèles testés** :
- Linear Regression
- Ridge Regression
- Lasso Regression
- Polynomial Regression
- Time Series models (ARIMA, ExponentialSmoothing)
- Ensemble methods

**Version optimisée** : `modele_prevision_ventes_v3_optimise.pkl`

**Performances** :
- Métrique principale : MAE, RMSE, R²
- Validation : Cross-validation temporelle
- [Voir le rapport Phase 5 pour les résultats détaillés]

### Modèle d'Optimisation des Stocks

**Type** : Optimization & Recommendation

**Objectif** : Minimiser les coûts de stockage tout en maintenant la disponibilité

**Approche** :
- Analyse de la durée d'occupation des stocks
- Corrélation demand/inventory
- Recommandations basées sur les patterns

**Output** : `stock_opt_pieces.csv` - Recommandations de stock optimal

---

## Résultats et performances

### Insights métier clés

✅ **Modèles de véhicules** : Identifiés les top 5 modèles représentant 40% des ventes
✅ **Saisonnalité** : Patterns de ventes clairs avec pics saisonniers identifiés
✅ **Distribution géographique** : Performances disparates entre agences
✅ **Stock** : Opportunités d'optimisation identifiées pour réduire les surcoûts
✅ **Pièces de rechange** : Données de consommation consolidées pour la maintenance

### Métriques de modèles

[À compléter avec les résultats spécifiques du rapport Phase 5]

- **R² Score** : [%]
- **MAE** : [valeur]
- **RMSE** : [valeur]
- **Accuracy globale** : [%]

---

## Dashboards et visualisations

### Dashboard Principal (Phase 6)
- Vue synthétique des KPIs
- Tendances temporelles
- Comparaisons inter-agences
- Alertes sur anomalies

**Accès** : `Simulateur_Stocks_AutoHall/Phase6_Dashboard_AutoHall.html`

### Simulateur de Stocks
- Simulation interactive de scénarios
- Prédictions en temps réel
- Calcul d'impact sur les coûts
- Export des recommandations

**Accès** : `Simulateur_Stocks_AutoHall/Simulateur_Stocks_AutoHall.html`

### Streamlit Application
- Exploration des données
- Visualisations interactives
- Prédictions par modèle
- Paramétrage en temps réel

**Accès** : `streamlit run frontend/streamlit_app.py`

### Rapport Analytique
- 13 visualisations statiques
- Analyse détaillée de chaque dimension
- Corrélations et insights

**Accès** : `Phase-4_Analyse_exploratoire/rapport_analyse_exploratoire.html`

---

## Documentation supplémentaire

Pour plus de détails, consulter :

- 📄 **Rapport complet** : `Rapport.pdf` (89 pages)
- 📊 **Cahier des charges** : `Phase-1_Cahier_des_charges/Cahier_des_charges_Phase1.docx`
- 🔍 **Rapports de phases** : Dans chaque dossier Phase-X
- 📖 **Notebooks** : `Phase-5_v3_Prevision_Ventes_Stock/Phase5_v3_Prevision_Ventes_Stock_optimise.ipynb`

---

## Contribution

Pour contribuer à ce projet :

1. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
2. Committer les changements (`git commit -m 'Add AmazingFeature'`)
3. Pousser vers la branche (`git push origin feature/AmazingFeature`)
4. Ouvrir une Pull Request

---

## Auteur

**Caouti Yahya**
- 4ème Année Ingénierie Informatique et Réseaux (4IIR) - EMSI
- Stage réalisé du 01/07/2026 au 31/08/2026

**Contact** :
- Email : [votre.email@example.com]
- LinkedIn : [profil LinkedIn]

**Encadrants** :
- Tuteur entreprise : Mohamed ZOUBAIR (Auto Hall)
- Tutrice académique : Loubna BOUHSAIEN (EMSI)

---

## Licence

Ce projet est fourni à titre éducatif dans le cadre d'un stage. 

⚖️ **Droits d'auteur** : Auto Hall / EMSI 2026

Pour toute utilisation commerciale, veuillez contacter les responsables du projet.

---

## Support & Questions

Pour toute question ou problème :

1. Consulter la [documentation](#documentation-supplémentaire)
2. Vérifier les issues GitHub
3. Contacter les encadrants du projet

---

## Historique des versions

### v3 (Optimisée) - 29/07/2026
- ✨ Optimisation des modèles ML
- 🚀 Amélioration des performances API
- 🎨 Interface Streamlit améliorée
- 📊 Dashboard optimisé

### v2 - 21/07/2026
- 🎯 Première version complète
- 📈 Intégration Flask + Streamlit
- 📊 Modèles entraînés et validés

### v1 - Prototype
- 🔧 Prototypage initial
- 📚 Consolidation et nettoyage données

---

## Remerciements

Merci à :
- **Auto Hall** pour l'accueil et les données
- **EMSI** pour l'encadrement académique
- **Équipe IT Auto Hall** pour le support technique
- **Toutes les personnes** ayant contribué à ce projet

---

**Dernière mise à jour** : 16 septembre 2026

**Status** : ✅ Projet finalisé et présenté

---

*Ce projet représente plusieurs mois de travail rigoureux combinant data science, software engineering et métier automobile. L'architecture modulaire permet une maintenance aisée et des évolutions futures.*
