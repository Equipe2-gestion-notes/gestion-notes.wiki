# Journal des incidents

Chaque incident de production (bug signalé sur une version publiée, commit disparu, etc.) est raconté ici, du plus récent au plus ancien.

## Procédure

1. **Issue** : ouvrir une issue qui décrit le constat et comment le reproduire (modèle « Signaler un bug »), milestone `v1.0.1` (ou suivante).
2. **Branche** : un bug en production se corrige dans `hotfix/<version>` créée depuis `main` :
   ```bash
   git switch main && git pull
   git switch -c hotfix/1.0.1
   ```
3. **Correction** : test qui reproduit le bug, correction, numéro de version mis à jour (`pyproject.toml` et `gestion_notes/__init__.py`).
4. **Publication** : pull request vers `main`, revue, fusion, puis tag annoté :
   ```bash
   git switch main && git pull
   git tag -a v1.0.1 -m "Version 1.0.1"
   git push origin v1.0.1
   ```
   La release et le site se mettent à jour tout seuls.
5. **Report** : pull request de `hotfix/1.0.1` vers `develop` pour que la correction ne soit pas perdue.
6. **Récit** : ajouter une entrée ci-dessous.

## Commandes utiles

| Besoin | Commande |
|---|---|
| Retrouver le commit qui a introduit un bug | `git bisect start <cassé> <sain>` puis `git bisect run python -m pytest -q <test>` puis `git bisect reset` |
| Retrouver un commit « disparu » (reset, rebase, branche supprimée) | `git reflog`, puis `git branch secours <empreinte>` |
| Annuler un commit déjà poussé, sans réécrire l'historique | `git revert <empreinte>` |
| Savoir qui a modifié une ligne et quand | `git blame <fichier>` ou `git log -L <début>,<fin>:<fichier>` |
| Chercher quand un texte est apparu ou a disparu | `git log -S "texte" --oneline` |

## Modèle d'entrée

```markdown
## AAAA-MM-JJ — Titre court de l'incident

- **Issue** : #<n°>
- **Version touchée** : vX.Y.Z
- **Constat** : ce qui a été observé, par qui, comment le reproduire.
- **Diagnostic** : la cause, et les commandes utilisées pour la trouver (avec leur sortie utile).
- **Correction** : branche, pull request, commit(s), nouvelle version publiée.
- **Leçon retenue** : ce qu'on fait pour que ça ne se reproduise pas.
```

---

## Incidents

*Aucun incident pour l'instant.*
