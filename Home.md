# Wiki de gestion-notes

**gestion-notes** est un petit outil en Python qui calcule les moyennes, les mentions et le classement d'une promotion à partir d'un fichier CSV.

Ce projet est le TP final du cours « Versionning avec Git et GitHub » (Bachelor 3, KEYCE). L'équipe le mène jusqu'à une version 1.0 publiée, puis traite les incidents de production comme une équipe en entreprise.

## Fonctionnalités

- lecture des notes depuis un fichier CSV ;
- calcul des moyennes, attribution des mentions, classement de la promotion ;
- affichage dans le terminal, export du classement en CSV (`--export`) et en JSON (`--json`) ;
- interface web Streamlit (`interface/app.py`), en cours d'évolution.

## Technologies

| Technologie | Utilisation |
|---|---|
| Python | l'application |
| Git et GitHub | versions, revues, issues, tableau Projects, wiki |
| pytest et ruff | tests automatisés et lint |
| GitHub Actions | intégration continue, release, site GitHub Pages |
| Streamlit | interface web |

## Organisation du dépôt

| Dossier | Contenu |
|---|---|
| `gestion_notes/` | logique métier (lecture, calculs, classement, export, ligne de commande) |
| `interface/` | interface web Streamlit |
| `donnees/` | fichiers CSV d'exemple |
| `tests/` | tests automatisés |
| `outils/` | scripts de l'équipe (construction du site, initialisation GitHub) |
| `site/` | sources du site GitHub Pages |
| `.github/` | workflows, modèles d'issue et de PR, CODEOWNERS, Dependabot |
| `.githooks/` | hooks Git partagés |

## Liens utiles

| Ressource | Lien |
|---|---|
| Dépôt | https://github.com/Equipe2-gestion-notes/gestion-notes |
| Site du projet (GitHub Pages) | https://equipe2-gestion-notes.github.io/gestion-notes/ |
| Releases | https://github.com/Equipe2-gestion-notes/gestion-notes/releases |
| Issues | https://github.com/Equipe2-gestion-notes/gestion-notes/issues |
| Discussions (décisions de l'équipe) | https://github.com/Equipe2-gestion-notes/gestion-notes/discussions |

## Pages du wiki

- [[Installation]] : installer le projet sous Windows, Linux et macOS, lancer les tests, la ligne de commande et l'interface web
- [[Conventions de l'équipe|Conventions-de-l'équipe]] : branches, messages de commit, pull requests, revues, hooks
- [[Journal des incidents|Journal-des-incidents]] : chaque incident de production, les commandes utilisées et la correction
- [[Critique de l'automatisation IA|Critique-de-l'automatisation-IA]] : la pré-revue des PR par IA, ses limites et ses risques

## Comment modifier ce wiki

Le wiki est un dépôt Git séparé du code. On le modifie en local, puis on pousse :

```bash
git clone https://github.com/Equipe2-gestion-notes/gestion-notes.wiki.git
cd gestion-notes.wiki
# modifier ou créer un fichier .md (un fichier = une page)
git add <page>.md
git commit -m "docs(wiki): <description>"
git push
```

Le nom du fichier donne le titre de la page : `Journal-des-incidents.md` devient « Journal des incidents ».
