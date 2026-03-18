# Détection d'Intrusions Réseau avec Machine Learning (SVM)

Ce projet implémente un modèle de classification basé sur l'algorithme **Support Vector Machine (SVM)** pour identifier les activités suspectes et les intrusions dans un réseau. Il a été réalisé dans le cadre de mon Master en Cryptographie et Sécurité de l'Information.

## 🚀 Présentation du Projet
L'objectif est de fournir une solution capable de distinguer le trafic réseau normal des attaques (DDoS, R2L, U2R, etc.) en utilisant le dataset **NSL-KDD** (ou KDD Cup 99). Le modèle atteint une **précision de 96%** sur l'ensemble de test.

## 🛠️ Stack Technique
- **Langage :** Python 3.8
- **Bibliothèques :** Pandas, Scikit-learn, Joblib, Matplotlib, Seaborn
- **Modèle :** Support Vector Machine (Kernel RBF)
- **Environnement :** Jupyter Notebook / Google Colab

## 📂 Structure du Dépôt
- `notebooks/` : Contient le Jupyter Notebook avec l'analyse exploratoire et l'entraînement.
- `models/` : Contient les fichiers sérialisés `svm_model.pkl` et `scaler.pkl`.
- `reports/` : Le rapport détaillé du projet (PDF).
- `requirements.txt` : Liste des dépendances Python.

## 📊 Résultats
Le modèle a été entraîné sur plus de 125 000 lignes de données. Voici les performances obtenues :
- **Précision :** 0.96
- **Recall :** 0.96
- **F1-Score :** 0.96

## ⚙️ Installation et Utilisation
1. Clonez le dépôt :
   ```bash
   git clone [https://github.com/votre-username/nom-du-repo.git](https://github.com/votre-username/nom-du-repo.git)
