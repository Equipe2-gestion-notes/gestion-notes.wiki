# Conventions de l'équipe — Gestion Notes

## 1. Objectif

Cette page définit les règles de collaboration et de développement que tous les membres de l'équipe doivent respecter.

L'objectif est de garantir un travail organisé, compréhensible et facilement intégrable dans le projet Gestion Notes.

## 2. Organisation des branches

Le projet utilise une organisation inspirée de GitFlow.

Deux branches principales sont utilisées :

- `main` : contient les versions stables du projet.
- `develop` : reçoit les nouvelles fonctionnalités et corrections avant leur intégration dans la version stable.

Chaque membre doit créer une branche personnelle pour travailler sur une tâche.

Exemples :

```bash
feature/17-interface-streamlit
feature/13-statut-admis
fix/9-moyenne-liste-vide
```

Les branches de fonctionnalités et de corrections doivent être créées à partir de `develop`.

## 3. Récupérer le projet

Chaque membre doit posséder une copie locale du dépôt.

Pour récupérer le projet :

```bash
git clone https://github.com/Equipe2-gestion-notes/gestion-notes.git
cd gestion-notes
```

Avant de commencer une nouvelle tâche, synchroniser les branches :

```bash
git switch develop
git pull origin develop
```

Créer ensuite sa branche de travail :

```bash
git switch -c feature/numero-description
```

Remplacer `numero-description` par le numéro de l'Issue et une description courte de la tâche.

## 4. Convention des messages de commit

Tous les commits doivent respecter la convention Conventional Commits.

Format :

```text
type: description courte
```

Types utilisés :

- `feat` : ajout d'une fonctionnalité.
- `fix` : correction d'un bug.
- `docs` : modification de la documentation.
- `test` : ajout ou modification de tests.
- `refactor` : amélioration du code sans changement fonctionnel.
- `chore` : maintenance et configuration du projet.

Exemples :

```bash
git commit -m "feat: add Streamlit interface"
git commit -m "fix: handle empty grade list"
git commit -m "docs: update installation guide"
```

Les messages doivent être courts, explicites et rédigés en anglais pour conserver une convention commune.

## 5. Envoyer son travail sur GitHub

Après avoir effectué et testé les modifications :

```bash
git add .
git commit -m "type: description"
git push -u origin nom-de-la-branche
```

Chaque membre doit utiliser son propre compte GitHub et ses propres informations Git pour contribuer au dépôt.

## 6. Pull Requests

Toute modification destinée à être intégrée dans `develop` doit passer par une Pull Request.

La procédure est la suivante :

1. Ouvrir le dépôt GitHub.
2. Accéder à l'onglet Pull requests.
3. Cliquer sur New pull request.
4. Choisir `develop` comme branche de destination.
5. Choisir sa branche de travail comme branche source.
6. Décrire les modifications effectuées.
7. Associer l'Issue correspondante avec `Closes #NUMERO`.
8. Créer la Pull Request.

Chaque Pull Request doit être examinée et approuvée par au moins un autre membre disposant des droits nécessaires.

L'auteur d'une Pull Request ne peut pas approuver sa propre Pull Request.

## 7. Revue de code

Avant l'intégration d'une Pull Request, le membre chargé de la revue doit :

- Examiner les fichiers modifiés.
- Vérifier la cohérence du code.
- Vérifier que les tests sont satisfaisants.
- Signaler les problèmes éventuels.
- Approuver la Pull Request si tout est correct.

Les remarques doivent être traitées avant la fusion.

## 8. Gestion des Issues

Les GitHub Issues servent à organiser les tâches, signaler les bugs et proposer des améliorations.

Chaque membre doit :

- Consulter les Issues qui lui sont attribuées.
- Comprendre les critères d'acceptation de sa tâche.
- Faire référence au numéro de l'Issue dans sa branche et sa Pull Request.
- Fermer l'Issue lorsque le travail correspondant est terminé et intégré.

Le suivi de l'avancement est réalisé dans GitHub Projects.

Les statuts utilisés sont :

- À faire.
- En cours.
- En revue.
- Terminé.

## 9. Bonnes pratiques

Tous les membres doivent :

- Récupérer les dernières modifications de `develop` avant de commencer une tâche.
- Travailler uniquement sur leurs branches dédiées.
- Tester leurs modifications avant de les envoyer.
- Éviter les commits contenant des fichiers inutiles.
- Ne jamais intégrer directement du code dans `main` ou `develop`.
- Ne jamais publier de mots de passe, clés privées ou fichiers contenant des secrets.
- Communiquer avec les autres membres en cas de conflit ou de difficulté.

## 10. Résolution des conflits

En cas de conflit Git, le membre concerné doit identifier les fichiers concernés, examiner les modifications et résoudre les divergences sans supprimer le travail des autres membres.

Après résolution, les modifications doivent être testées avant de poursuivre la Pull Request.

## 11. Respect des règles

Ces conventions s'appliquent à tous les membres de l'équipe, y compris au responsable du dépôt.

Elles permettent de garantir une collaboration équitable, une meilleure qualité du code et un historique Git compréhensible.

---

*Conventions de développement de l'équipe 2 — Gestion Notes.*