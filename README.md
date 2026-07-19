# Food-delivery-analytics-pipeline
Data analytics pipeline for a food delivery platform; cleaning, RFM segmentation, statistical testing, and visualization in Python (pandas, seaborn, statsmodels

## Table des matières


* Background and Overview
* Data Structure Overview
* Executive Summary
* Insights Deep Dive
* Recommendations


## 1. Background and Overview

FOOD+ est une plateforme de livraison de repas opérant dans plusieurs régions de Tunisie, mettant en relation des clients, des restaurants partenaires et un catalogue de plats. Ce projet a pour objectif de dérouler un pipeline complet de data analysis afin de transformer les données brutes de commandes en indicateurs exploitables pour la direction : qualité des données, dynamique du chiffre d'affaires, comportement client (RFM), et facteurs statistiquement liés au montant des commandes.

Objectifs du projet :


* Nettoyer et fiabiliser les données brutes de commandes (valeurs manquantes, doublons, outliers).
* Construire une table analytique unique en consolidant commandes, plats, clients et restaurants.
* Analyser la dynamique temporelle du CA et segmenter les clients (RFM).
* Tester statistiquement les relations entre variables clés (tests t, χ², régression OLS).
* Produire un tableau de bord visuel synthétisant les résultats.

Diagramme du pipeline :
![Diagram du pipeline](figures/dashboard.png)
 

Stack technique : Python 3, pandas, numpy, matplotlib, seaborn, scipy.stats, statsmodels.


## 2. Data Structure Overview

Le projet s'appuie sur 3 tables de dimensions et 1 table de faits, consolidées en une table analytique unique.

Modèle de données (schéma en étoile) :





## 3. Executive Summary

Le pipeline a permis de fiabiliser ~2 970 commandes exploitables (sur 3 025 brutes) et de dégager les tendances suivantes :


* 💰 CA mensuel irrégulier mais en reprise : creux marqué en décembre (~5 700€), remontée nette sur les deux derniers mois observés (~8 600€ en juin).
* 🍽️ Concentration des ventes : "Tacos poulet" (~24 000€) et "Plateau Traiteur" (~19 500€) dominent largement le classement des plats par CA.
* 👥 Clientèle segmentée en 4 groupes RFM : Excellent (57), Moyen (57), Bon (51), Faible (35). La base clients est globalement saine, avec une majorité de clients actifs ou fidèles.
* 📊 Panier moyen dépendant de la gamme de prix : écart significatif entre Premium (15.84€) et Standard (12.69€).
* 🗺️ Répartition des catégories dépendante de la région : le mix de plats vendus (Plat principal, Menu complet, etc.) varie significativement d'une région à l'autre.
* 📈 Facteurs explicatifs limités : la quantité d'articles et la gamme de prix n'expliquent que ~23% de la variance du montant des commandes. D'autres leviers (plat, restaurant, saisonnalité) jouent un rôle important.



## 4. Insights Deep Dive

* 4.1 Qualité et nettoyage des données


Valeurs manquantes traitées de façon différenciée : montant_commande imputé par la médiane (robuste aux extrêmes), categorie imputée par "Inconnu".
Doublons supprimés sur id_commande (première occurrence conservée).
Outliers traités par la règle IQR (1.5×) avec plafonnement (clip) plutôt que suppression, afin de préserver le volume de données.


* 4.2 Dynamique temporelle du chiffre d'affaires

Série mensuelle du CA lissée par une moyenne mobile 3 mois : creux de décembre suivi d'une reprise sur les 2 derniers mois (~+50%).

* 4.3 Segmentation RFM (Récence, Fréquence, Montant)

Chaque client est scoré de 1 à 5 sur ses quintiles de Récence, Fréquence et Montant, puis classé en 4 segments selon son score global.

* 4.4 Analyse statistique

* 4.5 Top plats et répartition géographique


"Tacos poulet" et "Plateau Traiteur" génèrent à eux seuls une part disproportionnée du CA, loin devant le reste du top 10.
Grand Tunis et Sahel concentrent le plus gros volume de commandes ; le Sahel se distingue par une proportion élevée de "Menu complet" malgré un volume total plus faible que Grand Tunis.

## 5. Recommendations
* Capitaliser sur les best-sellers : mettre en avant "Tacos poulet" et "Plateau Traiteur" dans les campagnes marketing et sécuriser leur chaîne d'approvisionnement, vu leur poids disproportionné dans le CA.
* Plan d'action anti-creux saisonnier : investiguer les causes du creux de décembre (concurrence, saisonnalité, fêtes) et préparer des promotions ciblées pour ce mois, en s'appuyant sur la dynamique positive observée en fin de période.
* Activer le segment "Faible" (35 clients) : lancer des campagnes de réactivation (offres de bienvenue, relances personnalisées) pour ce segment à risque de churn, et un programme de fidélité pour consolider le segment "Excellent".
* Adapter l'offre par région : ajuster le mix de plats proposés (ex. renforcer les "Menu complet" au Sahel) en fonction des préférences régionales mises en évidence par le test χ².
* Approfondir les leviers du panier moyen : le R² de 23% suggère que d'autres variables (type de plat, restaurant, moment de la journée) influencent fortement le montant des commandes. Enrichir le modèle avec ces variables pour affiner le pricing et les recommandations produit.
* Industrialiser le pipeline : automatiser l'exécution du notebook (nettoyage → consolidation → RFM → dashboard) en tâche planifiée pour un suivi mensuel du CA et des segments clients.
