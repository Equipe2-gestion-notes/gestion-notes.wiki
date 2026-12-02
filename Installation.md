# Installation

## Prérequis

- Python 3.10 ou plus récent (`python --version`)
- Git (`git --version`)
- Un compte GitHub membre de l'organisation `Equipe2-gestion-notes`
- Facultatif : GitHub CLI (`gh`) pour ouvrir les pull requests depuis le terminal
- Un navigateur web, pour l'interface Streamlit

Sous Linux et macOS, la commande s'appelle souvent `python3` au lieu de `python` (idem pour `pip3`).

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

Une fois l'environnement activé, `(.venv)` apparaît au début de la ligne du terminal.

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
python -m gestion_notes donnees/exemple.csv --json classement.json
```

Les fichiers exportés sont créés dans le dossier courant.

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

## 6. Lancer l'interface web (Streamlit)

Streamlit n'est pas dans les dépendances de développement : on l'installe à part, il n'est pas nécessaire pour la ligne de commande.

```bash
pip install streamlit
streamlit run interface/app.py
```

Le navigateur s'ouvre sur `http://localhost:8501` (sinon, ouvrir cette adresse à la main). `Ctrl + C` dans le terminal arrête le serveur.

## 7. Générer le site en local (facultatif)

```bash
python outils/construire_site.py   # produit _site/index.html
```

Le dossier `_site/` est ignoré par Git : en ligne, le site est produit et publié par le workflow `pages.yml`, jamais édité à la main.

## Problèmes fréquents

| Symptôme | Solution |
|---|---|
| `python` n'est pas reconnu | Python n'est pas dans le PATH : réinstaller en cochant « Add Python to PATH », ou essayer `py` (Windows) / `python3` (Linux, macOS) |
| `streamlit` ou `pytest` n'est pas reconnu | l'environnement virtuel n'est pas activé, ou l'outil n'est pas installé dedans |
| Fichier CSV introuvable | lancer la commande depuis la racine du dépôt (`gestion-notes/`) |
| Le port 8501 est déjà utilisé | arrêter l'autre serveur, ou `streamlit run interface/app.py --server.port 8502` |
| `fatal: not a git repository` | on n'est pas dans le dossier du dépôt : `cd gestion-notes` |
| Un commit est refusé par un hook | lire le message : format Conventional Commits ou fichier interdit (voir [[Conventions de l'équipe|Conventions-de-l'équipe]]) |
