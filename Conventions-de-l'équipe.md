# Conventions de l'équipe

Résumé des règles de travail. La référence complète est le fichier `CONTRIBUTING.md` du dépôt ; les décisions sont discutées dans l'onglet Discussions.

## Branches (GitFlow)

| Branche | Rôle | Part de | Revient dans |
|---|---|---|---|
| `main` | versions publiées et taguées | — | — |
| `develop` | intégration de la prochaine version | `main` | — |
| `feature/<n°>-<sujet>` | une fonctionnalité ou une tâche (n° = numéro de l'issue) | `develop` | `develop` |
| `fix/<n°>-<sujet>` | un bug trouvé avant publication | `develop` | `develop` |
| `release/<version>` | préparation d'une version (numéro de version) | `develop` | `main`, puis `develop` |
| `hotfix/<version>` | bug en production | `main` | `main`, puis `develop` |

Règles :

- **personne ne pousse directement sur `main` ni sur `develop`** : les rulesets l'interdisent, tout passe par une pull request ;
- **pas de `git push --force`** sur une branche partagée ; après un `git rebase -i` sur sa propre branche, utiliser `git push --force-with-lease` ;
- chaque version est marquée par un **tag annoté SemVer** (`v1.0.0`, `v1.0.1`) posé sur `main` ;
- les branches fusionnées sont supprimées.

### SemVer en bref

`vMAJEUR.MINEUR.CORRECTIF` : on augmente CORRECTIF pour un bug corrigé (1.0.0 → 1.0.1), MINEUR pour une fonctionnalité compatible (1.0.1 → 1.1.0), MAJEUR pour un changement incompatible (1.1.0 → 2.0.0).

## Messages de commit (Conventional Commits)

Format : `type(portée): description`, la portée est facultative.

| Type | Quand l'utiliser |
|---|---|
| `feat` | nouvelle fonctionnalité |
| `fix` | correction de bug |
| `docs` | documentation (README, wiki) |
| `test` | tests |
| `refactor` | réécriture sans changement de comportement |
| `style` | mise en forme |
| `ci` | GitHub Actions |
| `chore` | organisation, outillage, numéro de version |

Exemples : `feat(notes): moyenne pondérée`, `fix(classement): ex aequo par ordre alphabétique`, `ci(pages): publie le site sur GitHub Pages`.

- **Un commit = une modification logique** (commit atomique).
- Pas de commit « wip » ni « correction typo » dans une pull request : on nettoie la branche avant la revue avec `git rebase -i develop` (`squash`/`fixup` pour fusionner, `reword` pour renommer, `drop` pour supprimer).

## Hooks partagés

Versionnés dans `.githooks/`, activés par chaque membre avec `git config core.hooksPath .githooks` :

- `commit-msg` refuse un message qui ne suit pas Conventional Commits ;
- `pre-commit` refuse un fichier `.env`, une clé privée et tout fichier de plus de 5 Mo.

Un hook se contourne avec `--no-verify` : la CI refait donc la vérification des messages sur chaque pull request. Le fichier `.gitattributes` force les fins de ligne Unix (LF) sur les hooks pour qu'ils fonctionnent aussi sous Windows.

## Démarrer une tâche

```bash
git switch develop
git pull                                  # partir d'un develop à jour
git switch -c feature/<n°>-<sujet>        # ex. feature/15-export-json
# ... modifications, commits atomiques ...
git push -u origin feature/<n°>-<sujet>
```

## Pull requests et revues

1. S'assigner l'issue et passer sa carte en « En cours » sur le tableau Projects.
2. Créer la branche depuis un `develop` à jour, committer, nettoyer, pousser.
3. Ouvrir la pull request vers `develop` (sauf `release/` et `hotfix/` vers `main`), avec `Closes #<n°>` dans la description. Passer la carte en « En revue ».
4. Signaler dans la description si un outil d'IA a été utilisé.
5. Un **autre membre** relit pour de vrai : commentaires sur les lignes, questions, puis *Approve* ou *Request changes*. L'auteur ne peut pas approuver sa propre PR.
6. La CI (pytest, ruff, messages de commit) doit être verte.
7. Fusion par **merge commit** pour garder la branche visible dans l'historique. La carte passe en « Terminé ».
8. Fermer l'issue : `Closes #<n°>` ne ferme l'issue automatiquement que lors d'une fusion dans la branche par défaut (`main`). Pour une PR vers `develop`, on ferme l'issue à la main en citant la PR.

Ce que vérifie le relecteur : les fichiers modifiés un par un, que le code fait ce que demande l'issue, que des tests couvrent le changement, que les messages de commit respectent la convention, et qu'aucun fichier inutile ou secret n'est ajouté. Les remarques sont traitées avant la fusion.

## Conflits

Les issues marquées `conflit prévu` touchent le même code. Le conflit se résout **en local** :

```bash
git switch feature/<n°>-<sujet>
git fetch origin
git merge origin/develop        # ou : git rebase origin/develop
# ouvrir les fichiers en conflit, garder le bon code, supprimer les marqueurs <<<<<<< ======= >>>>>>>
git add <fichier>
git commit                       # (ou git rebase --continue)
pytest
git push
```

## Sécurité

Aucun secret dans le dépôt, même pour un essai : pas de `.env`, de mot de passe, de jeton ni de clé privée. Les actions GitHub sont épinglées par empreinte complète (SHA) avec la version en commentaire, et chaque workflow déclare des `permissions` minimales.
