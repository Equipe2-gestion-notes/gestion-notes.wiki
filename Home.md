# Wiki de gestion-notes

**gestion-notes** est un petit outil en Python qui calcule les moyennes, les mentions et le classement d'une promotion à partir d'un fichier CSV.

Ce projet est le TP final du cours « Versionning avec Git et GitHub » (Bachelor 3, KEYCE). L'équipe le mène jusqu'à une version 1.0 publiée, puis traite les incidents de production comme une équipe en entreprise.

## Liens utiles

| Ressource | Lien |
|---|---|
| Dépôt | https://github.com/Equipe2-gestion-notes/gestion-notes |
| Site du projet (GitHub Pages) | https://equipe2-gestion-notes.github.io/gestion-notes/ |
| Releases | https://github.com/Equipe2-gestion-notes/gestion-notes/releases |
| Issues | https://github.com/Equipe2-gestion-notes/gestion-notes/issues |
| Discussions (décisions de l'équipe) | https://github.com/Equipe2-gestion-notes/gestion-notes/discussions |

## Pages du wiki

- [[Installation]] : installer le projet, lancer les tests et la ligne de commande
- [[Conventions de l'équipe|Conventions-de-l'équipe]] : branches, messages de commit, pull requests, revues, hooks
- [[Journal des incidents|Journal-des-incidents]] : chaque incident de production, les commandes utilisées et la correction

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
