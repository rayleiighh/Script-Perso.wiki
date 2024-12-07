# Rapport sur l’utilisation des outils d’IA

Pour ce projet, j’ai utilisé **ChatGPT** pour m’aider sur quelques points techniques et pour améliorer certaines parties du code. Voici ce que j’ai fait avec cet outil et comment il m’a été utile.

## Outils utilisés
- **ChatGPT** : Je l’ai utilisé pour :
1. Comprendre et résoudre des problèmes liés aux **chemins relatifs** dans mon projet.
2. Écrire des **tests unitaires** pour vérifier que les fonctionnalités fonctionnaient bien.
3. Optimiser certaines parties du code principal, comme la génération de rapport et les recherches rapides.

## Comment ChatGPT m’a aidé
### Gestion des chemins relatifs
J’ai eu des difficultés à organiser les chemins de fichiers dans mon projet, surtout pour que les scripts trouvent les fichiers dans différents dossiers. ChatGPT m’a proposé des solutions claires, notamment en utilisant `os.path` pour créer des chemins dynamiques. Grâce à ça, le projet est devenu plus flexible et les fichiers sont bien accessibles.

### Tests unitaires
Je voulais m’assurer que mes fonctionnalités étaient fiables, mais je n’étais pas sûr de comment couvrir tous les cas possibles. ChatGPT m’a guidé pour écrire des tests dans les fichiers `test_rapport.py` et `test_recherche.py`. Il m’a aussi aidé à identifier des cas limites, comme tester des fichiers CSV mal formatés ou vérifier les résultats d’une recherche spécifique. Par exemple, pour la recherche par quantité, il m’a aidé à corriger une erreur où plusieurs résultats étaient retournés au lieu d’un seul.

### Amélioration des fonctionnalités
ChatGPT m’a aussi aidé à optimiser les fonctionnalités que j’avais déjà mises en place. Par exemple, dans la génération du rapport, il m’a conseillé d’ajouter une ligne "TOTAL" qui affiche les quantités et les valeurs globales. Pour la recherche rapide, il m’a donné des astuces pour gérer des filtres spécifiques et des cas particuliers.

## Mon expérience avec ChatGPT
### Ce qui a bien marché
1. L’outil était très utile pour expliquer des concepts comme les chemins relatifs ou les tests unitaires.
2. Les solutions proposées étaient claires et souvent directement applicables.
3. Quand je rencontrais des erreurs, ChatGPT m’a aidé à trouver rapidement les causes et à les corriger.

### Ce qui a moins bien marché
1. Certaines solutions n’étaient pas adaptées à ma structure, et j’ai dû les ajuster moi-même.
2. Parfois, les réponses initiales étaient trop générales, donc j’ai dû reformuler ma question pour obtenir une solution précise.

## Exemple concret
Un bon exemple de l’aide apportée par ChatGPT est sur la fonctionnalité `rechercher_donnees`. Dans un test, la recherche retournait plus de résultats que prévu. ChatGPT m’a permis de comprendre pourquoi et de décider s’il fallait changer le code ou ajuster le test. Grâce à ça, j’ai pu corriger le problème et rendre la fonctionnalité plus cohérente.

## Conclusion
ChatGPT m’a vraiment aidé sur des points spécifiques comme les chemins relatifs, les tests unitaires, et l’amélioration des fonctionnalités principales. Son aide m’a permis de gagner du temps et de rendre mon projet plus robuste. Cet outil a été un vrai plus pour finaliser le travail avec qualité.
