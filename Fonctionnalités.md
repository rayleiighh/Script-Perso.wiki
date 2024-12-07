# Fonctionnalités du programme

## Fonctionnalité 1 : Consolidation des fichiers CSV
- **Spécifique** : Le programme a consolidé plusieurs fichiers CSV (chacun représentant une catégorie de produits) en un fichier unique ou une base de données.
- **Mesurable** : La consolidation a pris moins de 2 secondes pour des fichiers de taille moyenne.
- **Atteignable** : `pandas` a été utilisé pour lire, combiner et exporter les données.
- **Pertinent** : La consolidation a permis de gérer plus facilement tous les stocks dans un seul fichier.
- **Temporel** : Cette fonctionnalité a été réalisée en 2 jours.

## Fonctionnalité 2 : Recherche rapide
- **Spécifique** : Le programme a permis de rechercher des produits ou catégories en fonction du nom, de la quantité ou du prix. Si plusieurs produits correspondent, tous les résultats sont retournés.
- **Mesurable** : La recherche a retourné les résultats en moins d'une seconde.
- **Atteignable** : `pandas` a été utilisé pour effectuer les recherches dans le fichier consolidé.
- **Pertinent** : Cette fonctionnalité a permis à l'entreprise de trouver rapidement les informations nécessaires.
- **Temporel** : Cette fonctionnalité a été prête en 1 jour.

## Fonctionnalité 3 : Génération de rapport
- **Spécifique** : Le programme a généré un rapport récapitulatif des stocks, incluant les quantités, catégories, prix par produit, et une ligne "TOTAL" avec les totaux globaux.
- **Mesurable** : Le rapport comprenait une liste des produits, leur quantité disponible, et leur prix unitaire.
- **Atteignable** : `pandas` a été utilisé pour résumer les données et générer un fichier CSV ou PDF.
- **Pertinent** : Cette fonctionnalité a aidé à suivre précisément l'état des stocks.
- **Temporel** : Cette fonctionnalité a été prête en 1 jour.

## Fonctionnalité 4 : Tests unitaires
- **Spécifique** : Des tests unitaires ont été mis en place pour valider chaque fonctionnalité clé du programme (consolidation, recherche, génération de rapport), y compris des cas limites (par exemple, fichiers CSV manquants ou mal formatés).
- **Mesurable** : Chaque test a vérifié la bonne exécution des fonctionnalités et a permis d'identifier et de corriger les éventuelles erreurs.
- **Atteignable** : `unittest` a été utilisé pour écrire et exécuter ces tests.
- **Pertinent** : Ces tests ont assuré la qualité et la fiabilité du code.
- **Temporel** : Les tests unitaires ont été finalisés en 2 jours.
