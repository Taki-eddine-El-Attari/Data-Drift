# 📘 Projet : Détection de Data Drift Post-Déploiement

## 📝 Description

Ce projet démontre comment détecter et mesurer le **data drift** (changement de distribution des données) après le déploiement d'un modèle de Machine Learning en production. Le data drift est un phénomène courant qui peut dégrader les performances d'un modèle au fil du temps.

## 🎯 Objectifs

1. **Simuler un modèle ML déjà déployé** (Phase A - données d'entraînement)
2. **Simuler des données de production avec dérive** (Phase B - données en production)
3. **Détecter statistiquement le drift** avec le test de Kolmogorov-Smirnov (KS)
4. **Mesurer l'impact du drift** sur la performance du modèle (métrique AUC)
5. **Quantifier l'incertitude** via des intervalles de confiance (bootstrapping)

## 📊 Méthodologie

### Phase A : Données de référence
- Génération d'un jeu de données synthétique
- Entraînement d'un modèle de régression logistique
- Évaluation de la performance de référence (AUC)

### Phase B : Données en production
- Simulation d'un drift en modifiant la distribution de certaines variables
- Détection statistique du drift avec le test KS
- Mesure de la dégradation de performance

### Analyse statistique
- Test de Kolmogorov-Smirnov pour détecter les changements de distribution
- Bootstrapping pour calculer les intervalles de confiance à 95%
- Comparaison des performances avant/après drift

## 🛠️ Installation

### Prérequis
- Python 3.8 ou supérieur
- pip (gestionnaire de paquets Python)

### Étapes d'installation

1. **Cloner ou télécharger le projet**

2. **Créer un environnement virtuel**
   ```bash
   python -m venv venv
   ```

3. **Activer l'environnement virtuel**
   - Windows :
     ```bash
     venv\Scripts\activate
     ```
   - Linux/Mac :
     ```bash
     source venv/bin/activate
     ```

4. **Installer les dépendances**
   ```bash
   pip install -r requirements.txt
   ```

## 🚀 Utilisation

1. **Lancer Jupyter Notebook**
   ```bash
   jupyter notebook
   ```

2. **Ouvrir le fichier** `data_drift_detection.ipynb`

3. **Exécuter les cellules** dans l'ordre (de haut en bas)

## 📦 Dépendances

- **numpy** : Calculs numériques
- **pandas** : Manipulation de données
- **scikit-learn** : Modèles de Machine Learning
- **scipy** : Tests statistiques (test KS)
- **matplotlib** : Visualisations
- **jupyter** : Environnement notebook

## 📈 Résultats attendus

- **Détection du drift** : Le test KS devrait montrer des p-values < 0.05 pour les features modifiées
- **Impact sur la performance** : Baisse de l'AUC entre Phase A et Phase B
- **Intervalles de confiance** : Confirmation statistique de la dégradation

## 🔍 Concepts clés

### Test de Kolmogorov-Smirnov (KS)
- Test statistique non-paramétrique
- Compare deux distributions
- H0 : les distributions sont identiques
- Si p-value < 0.05 → drift détecté

### Bootstrapping
- Méthode de rééchantillonnage
- Estime l'incertitude d'une métrique
- Calcule des intervalles de confiance robustes

### AUC (Area Under Curve)
- Métrique de performance pour la classification
- Varie entre 0 et 1
- Plus l'AUC est proche de 1, meilleur est le modèle

## 📚 Structure du projet

```
Data Drift/
│
├── data_drift_detection.ipynb    # Notebook principal
├── requirements.txt               # Dépendances Python
├── README.md                      # Documentation
└── venv/                          # Environnement virtuel (à créer)
```

## 🎓 Contexte académique

Ce projet a été réalisé dans le cadre du cours **Mathématiques pour l'Analyse de Données** (Master S1).

## 📝 Licence

Ce projet est à usage éducatif.

## 👤 Auteur

Projet réalisé pour le Master en Analyse de Données

---

**Note** : Ce projet utilise des données synthétiques à des fins pédagogiques. Dans un contexte réel, vous devrez adapter le code à vos propres données de production.
