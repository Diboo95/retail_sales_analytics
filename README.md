Analyse des Ventes — Projet Python Stats



Objectif du projet :



Ce projet a pour objectif d'analyser les facteurs influençant les ventes d'une boutique e-commerce.

L'analyse vise à identifier les produits clés, comprendre le comportement des clients et formuler des recommandations business concrètes.



Dataset :



Le dataset utilisé contient des informations sur des transactions e-commerce, incluant :



Clients (client\_id, genre, année de naissance)

Produits (id\_prod, prix, catégorie)

Transactions (679 532 entrées : produit, date, session, client)



Technologies utilisées :



Python

Pandas

NumPy

Seaborn / Matplotlib (pour la visualisation)



Étapes du projet :



1\. Import des données



Chargement des 3 datasets et des librairies nécessaires à l'analyse.



2\. Exploration des données (EDA)



Aperçu des données (head, describe)

Analyse des dimensions des datasets

Étude des types de variables

Statistiques descriptives

Détection des valeurs manquantes



3\. Préparation des données



Détection et correction de 5 anomalies : prix négatif, mauvais type de date, produit inexistant, dates corrompues ("test\_"), doublons

Conversion des types de colonnes

Fusion des datasets



4\. Analyse exploratoire



Évolution du CA et des transactions par mois

Top 10 / Flop 10 produits en volume et en CA

Courbe de Pareto

Répartition des ventes par catégorie, genre et tranche d'âge



5\. Analyse clients



Fréquence et panier moyen par tranche d'âge

Comportement d'achat selon le genre

Préférences produits selon l'âge



Résultats \& insights :



Baisse de CA de 36.8% en octobre 2021 expliquée par une chute du nombre de transactions

20% des produits génèrent 80% du chiffre d'affaires (loi de Pareto)

Les 35-54 ans sont le segment le plus actif en fréquence d'achat

Les 15-24 ans ont le panier moyen le plus élevé (+35€)

La catégorie 2 est peu vendue mais très rentable par unité



Améliorations possibles :



Ajouter une analyse RFM (Récence, Fréquence, Montant) pour segmenter les clients

Construire un modèle de prédiction du chiffre d'affaires

Tester des algorithmes de recommandation produit



Structure du projet :



/data

/notebooks

README.md

Auteur



Projet réalisé par Thibault GADOUD

