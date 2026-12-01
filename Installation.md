# Installation

## Prérequis

- Python 3.10 ou plus récent (`python --version`)
- Git (`git --version`)
- Un compte GitHub membre de l'organisation `Equipe2-gestion-notes`
- Facultatif : GitHub CLI (`gh`) pour ouvrir les pull requests depuis le terminal

## 1. Récupérer le dépôt

```bash
git clone https://github.com/Equipe2-gestion-notes/gestion-notes.git
cd gestion-notes
git switch develop
```

Configurer son identité : l'adresse doit être celle de son compte GitHub, sinon les commits ne sont pas rattachés au compte.

```bash
git config user.name  "login-github"
git config user.email "adresse@du-compte-github"
```

## 2. Créer l'environnement virtuel et installer

```bash
python -m venv .venv
```

Activer l'environnement :

| Système | Commande |
|---|---|
| Windows (PowerShell) | `.venv\Scripts\Activate.ps1` |
| Windows (Git Bash) | `source .venv/Scripts/activate` |
| Linux / macOS | `source .venv/bin/activate` |

Sous Windows, si PowerShell refuse d'exécuter le script : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

Installer le projet et les outils de développement (pytest, ruff, build) :

```bash
pip install -e ".[dev]"
```

## 3. Activer les hooks partagés

```bash
git config core.hooksPath .githooks
git config --get core.hooksPath   # doit afficher .githooks
```

Voir [[Conventions de l'équipe|Conventions-de-l'équipe]] pour ce que vérifient les hooks.

## 4. Vérifier que tout fonctionne

```bash
pytest          # les tests
ruff check .    # le lint
```

## 5. Utiliser l'outil

```bash
python -m gestion_notes donnees/exemple.csv
python -m gestion_notes donnees/exemple.csv --export classement.csv
```

Le fichier CSV contient une ligne par étudiant, séparateur point-virgule : le nom puis les notes sur 20 (`Abena;12;14;13`). Les lignes qui commencent par `#` sont ignorées.

Exemple de sortie avec `donnees/exemple.csv` (version 0.9.0) :

```
  1  Carine        17.00  Très bien
  2  Emmanuel      15.00  Bien
  3  Bella         13.00  Assez bien
  4  Abena         13.00  Assez bien
  5  Fanta         11.00  Passable
  6  Daouda         9.33  Ajourné
```

Bella apparaît avant Abena alors qu'elles sont ex aequo : c'est le bug connu « Les ex aequo ne sont plus classés par ordre alphabétique », traité dans une issue.

## 6. Générer le site en local (facultatif)

```bash
python outils/construire_site.py   # produit _site/index.html
```

Le dossier `_site/` est ignoré par Git : en ligne, le site est produit et publié par le workflow `pages.yml`, jamais édité à la main.
