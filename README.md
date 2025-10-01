# Proof of Concept – Corrélation météo et catastrophes

## 🎯 Objectif
Ce notebook est une **preuve de concept** visant à :
1. Explorer si une **corrélation existe entre les conditions météorologiques précédant les catastrophes et leur survenue**.
2. Montrer ma **familiarité avec les concepts et outils d’analyse de données** (Python, Pandas, Matplotlib, etc.).
3. Illustrer la **démarche qui a été adoptée pour aborder ce problème de data science** : nettoyage de données léger, formulation d’hypothèses, exploration, visualisation et pistes de modélisation.

## 📊 Données
Les données utilisées sont issues d’un dataset réel combinant :
- **Conditions météorologiques** : température, précipitations, vent, etc.
- **Informations sur les catastrophes** : type, date.

*(Les scripts ayant servi à récupérer les données ne sont pas inclus dans ce repo.)*

## ⚙️ Méthodologie
1. **Préparation des données** : nettoyage, gestion des valeurs manquantes, harmonisation des formats.
2. **Exploration et visualisation** : recherche de tendances et corrélations.
3. **Premières pistes de modélisation** : tests exploratoires pour prédire la survenue de catastrophes en fonction de variables météo.
4. **Conclusion** : limites, améliorations possibles.

## 🚀 Résultats attendus
- Identifier si certaines conditions météo extrêmes précèdent systématiquement certains types de catastrophes.
- Mettre en évidence la faisabilité d’un modèle prédictif combinant météo + événements passés.
- Démontrer une capacité à structurer une approche analytique reproductible.

## 📂 Contenu du repo
- Notebook Jupyter : `Exploration d'un dataset réel.ipynb`
- Fichiers CSV : `dataset_meteo_Antananarivo.csv`, `disasters.csv`, et `météo-vs-disaster.csv`
