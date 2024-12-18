# Cahier des Charges - Gestion des Stocks
PS : En _Italique_ ce que j'ai rajouté au rapport généré par ia

## 1. Contexte
Une entreprise locale fournit des fichiers CSV contenant des informations sur ses stocks (produit, quantité, prix, catégorie, etc.). Chaque fichier correspond à une catégorie ou un département différent. L'entreprise souhaite centraliser ces informations et pouvoir effectuer des recherches rapidement, ainsi que générer des rapports récapitulatifs exportables.

## 2. Objectifs
Consolider les fichiers CSV : Fusionner les fichiers CSV en une base unique.
Rechercher des informations : Permettre la recherche par produit, catégorie, prix, quantité, etc.
Générer un rapport : Produire un rapport exportable des stocks (en format CSV ou Excel).
## 3. Fonctionnalités
### 3.1. Consolidation des fichiers CSV
- Fusionner plusieurs fichiers CSV en un seul fichier consolidé.
### 3.2. Recherche
- Recherche par nom de produit.
- Recherche par catégorie.
- _Rechercher un certain nombres d'élément._
### 3.3. Rapport récapitulatif
- Générer un rapport des stocks avec nom, quantité, prix, catégorie.
- Exporter le rapport en format CSV ou Excel.
## 4. Technologies
Python pour le développement de l'application.
Utilisation des bibliothèques csv pour gérer les fichiers CSV, _os pour gérer les fichiers_ et argparse pour l'interface en ligne de commande.
## 5. Livrables
Code source de l'application.
Fichier CSV consolidé ou base de données.
Rapport exportable au format _CSV ou_ Excel.
## 6. Délais
- Phase 1 : Développement de la consolidation des fichiers (1 semaine).
- Phase 2 : Développement des fonctionnalités de recherche (1 semaine).
- Phase 3 : Génération et exportation des rapports (1 semaine).
- Phase 4 : Tests et documentation (1 semaine).