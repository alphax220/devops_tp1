# Charte de collaboration

## 1. Convention de nommage des branches

Chaque fonctionnalité ou correction doit être développée dans une branche dédiée.

Convention de nommage :

- `main` : branche principale et stable du projet.
- `feature/nom-fonctionnalite` : ajout d'une fonctionnalité.
- `fix/nom-correction` : correction d'un bug.
- `docs/nom-documentation` : modification de la documentation.
- `refactor/nom-refactoring` : amélioration du code sans changement fonctionnel.

Les noms des branches doivent être explicites, courts et écrits en minuscules, avec des tirets pour séparer les mots.

## 2. Règles de commits

Chaque commit doit représenter une modification précise et cohérente.

Convention de rédaction :

- `feat:` ajout d'une fonctionnalité.
- `fix:` correction d'un problème.
- `docs:` modification de la documentation.
- `refactor:` restructuration du code.
- `test:` ajout ou modification de tests.
- `chore:` tâches de maintenance.

Exemples :
- `docs: ajouter la charte de collaboration`
- `feat: ajouter la page d'accueil`
- `fix: corriger le lien de navigation`

Les commits doivent être atomiques, compréhensibles et suffisamment petits pour faciliter la revue.

## 3. Critères de revue (Code Review)

Avant toute fusion dans `main`, les modifications doivent être examinées.

Les critères de revue sont :
- Vérifier que les changements répondent au besoin initial.
- Vérifier la lisibilité et la cohérence des modifications.
- Vérifier que les fichiers inutiles ou temporaires ne sont pas ajoutés.
- Vérifier que la documentation est à jour.
- Vérifier que les tests passent, lorsqu'ils existent.
- Vérifier qu'aucun conflit n'est présent.

Les remarques doivent être formulées de manière constructive et respectueuse.

## 4. Traitement des conflits

En cas de conflit lors d'une fusion :

1. Identifier les fichiers concernés avec `git status`.
2. Ouvrir les fichiers en conflit.
3. Examiner les différentes versions du contenu.
4. Conserver ou combiner les modifications pertinentes.
5. Supprimer les marqueurs de conflit Git.
6. Vérifier le résultat.
7. Ajouter les fichiers corrigés avec `git add`.
8. Terminer la fusion avec `git commit` si nécessaire.

Aucun conflit ne doit être résolu en supprimant arbitrairement le travail d'un autre contributeur.

## 5. Definition of Done (DoD)

Une tâche est considérée comme terminée lorsque :

- Le besoin demandé est satisfait.
- Les modifications sont enregistrées dans des commits clairs.
- Le code ou la documentation est lisible et cohérent.
- Les tests nécessaires ont été exécutés avec succès, lorsqu'ils existent.
- La revue a été effectuée lorsque le processus l'exige.
- Aucun conflit non résolu ne subsiste.
- Les modifications sont fusionnées dans `main`.
- La branche principale est publiée et synchronisée avec le dépôt distant.