# 🌊 Projet de Classification du Risque d'Inondation en Tanzanie

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)

## 📋 Description

Ce projet utilise l'intelligence artificielle et les techniques de machine learning pour prédire le **risque d'inondation** (Faible, Moyen, Élevé) en se basant sur des données géographiques et environnementales de la Tanzanie.

Le projet implémente et compare **6 algorithmes de classification** différents pour identifier le modèle le plus performant.

## 👥 Équipe

- **Aarab Hatim**
- **Arakrak Sami**
- **Lamrhaouar Adham**
- **Ahl Sahaba Abdelbari**
- **Boulahrouf Hamza**

**Cours :** Géo-Information - Intelligence Artificielle  
**Institution :** FST 2026-2028

## 🎯 Objectifs

1. Analyser les données géographiques et environnementales de la Tanzanie
2. Prédire le niveau de risque d'inondation (3 classes)
3. Comparer 6 algorithmes de classification
4. Optimiser les hyperparamètres des modèles
5. Créer une interface interactive pour les prédictions

## 📊 Données

### Source
Le fichier `geo_flood_risk_data.csv` contient les données d'entraînement.

### Variables Utilisées

| Variable | Description | Unité |
|----------|-------------|-------|
| `altitude_m` | Altitude du point | mètres |
| `pente_pct` | Pourcentage de pente du terrain | % |
| `dist_riviere_km` | Distance à la rivière la plus proche | km |
| `precip_mm` | Précipitations annuelles moyennes | mm |
| `perm_sol` | Perméabilité du sol | 0-1 |
| `longitude` | Coordonnée géographique | degrés |
| `latitude` | Coordonnée géographique | degrés |
| **`risque_inondation`** | **Variable cible** (Faible/Moyen/Élevé) | - |

## 🤖 Modèles Implémentés

1. **Régression Logistique** - Modèle linéaire de référence
2. **Arbre de Décision** - Modèle simple et interprétable
3. **Random Forest** - Ensemble de arbres de décision
4. **K-Nearest Neighbors (KNN)** - Classification par proximité
5. **Support Vector Machine (SVM)** - Séparation par hyperplan optimal
6. **Gradient Boosting** - Ensemble boosting performant

## 🚀 Installation

### Prérequis

- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)
- Jupyter Notebook ou JupyterLab

### Étapes d'installation

1. **Cloner le dépôt**
```bash
git clone https://github.com/votre-username/geo_flood_risk_Tanzania.git
cd geo_flood_risk_Tanzania
```

2. **Créer un environnement virtuel (recommandé)**
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate
```

3. **Installer les dépendances**
```bash
pip install -r requirements.txt
```

4. **Lancer Jupyter Notebook**
```bash
jupyter notebook projet2_geo_infoo.ipynb
```

## 📖 Utilisation

### 1. Analyse Exploratoire des Données (EDA)

Le notebook commence par une analyse complète :
- Statistiques descriptives
- Visualisation des distributions
- Analyse des corrélations
- Cartographie géographique des risques

### 2. Prétraitement des Données

- Traitement des valeurs manquantes
- Normalisation des variables numériques
- Encodage de la variable cible
- Équilibrage des classes (SMOTE)

### 3. Entraînement des Modèles

Chaque modèle est entraîné avec :
- Séparation train/test (80/20)
- Validation croisée (5 folds)
- Optimisation des hyperparamètres (GridSearch)

### 4. Évaluation des Performances

Métriques utilisées :
- **Accuracy** (Précision globale)
- **Precision, Recall, F1-Score** par classe
- **Matrice de confusion**
- **Courbes ROC** (si applicable)

### 5. Interface Interactive

Le notebook inclut un **menu interactif** permettant de :
- Sélectionner un modèle
- Ajuster les hyperparamètres
- Entrer des données personnalisées
- Obtenir une prédiction en temps réel

## 📈 Résultats

Les résultats détaillés de chaque modèle sont disponibles dans le notebook, incluant :
- Comparaison des performances
- Graphiques de visualisation
- Recommandations sur le meilleur modèle

## 🗂️ Structure du Projet

```
geo_flood_risk_Tanzania/
│
├── README.md                      # Ce fichier
├── requirements.txt               # Dépendances Python
├── .gitignore                     # Fichiers à ignorer par Git
├── LICENSE                        # Licence du projet
│
├── geo_flood_risk_data.csv        # Données d'entraînement
├── projet2_geo_infoo.ipynb        # Notebook principal
│
└── docs/                          # Documentation supplémentaire (optionnel)
    └── guide_utilisation.md
```

## 🔧 Technologies Utilisées

- **Python 3.8+**
- **Pandas** - Manipulation de données
- **NumPy** - Calculs numériques
- **Scikit-learn** - Algorithmes de ML
- **Matplotlib & Seaborn** - Visualisation
- **imbalanced-learn** - Gestion du déséquilibre des classes
- **Jupyter** - Environnement interactif

## 📝 Notes Importantes

- Les données sont spécifiques à la Tanzanie
- Les modèles sont optimisés pour ce jeu de données
- Les prédictions en dehors des plages de valeurs observées peuvent être moins fiables

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Forkez le projet
2. Créez une branche pour votre fonctionnalité (`git checkout -b feature/AmazingFeature`)
3. Committez vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Poussez vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrez une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 📧 Contact

Pour toute question ou suggestion, n'hésitez pas à :
- Ouvrir une **issue** sur GitHub
- Contacter l'équipe via [votre email]

## 🙏 Remerciements

- Professeur du cours de Géo-Information
- Faculté des Sciences et Techniques (FST)
- Sources de données géographiques de la Tanzanie

---

**⭐ Si ce projet vous a été utile, n'hésitez pas à lui donner une étoile sur GitHub !**
