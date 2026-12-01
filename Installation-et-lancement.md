# Installation et lancement du projet Gestion Notes

Ce guide explique comment installer, configurer et lancer le projet Gestion Notes sur Windows, Linux et macOS.

## 1. Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- **Python** : pour exécuter l'application.
- **Git** : pour récupérer le code source du projet.
- **Un terminal** : PowerShell ou Git Bash sous Windows, Terminal sous Linux et macOS.
- **Un navigateur Web** : pour accéder à l'interface Streamlit.

Pour vérifier les installations, exécutez :

```bash
python --version
git --version
```

Sous certains systèmes, la commande Python peut être `python3` au lieu de `python`.

## 2. Récupération du projet

Ouvrez votre terminal et exécutez :

```bash
git clone https://github.com/Equipe2-gestion-notes/gestion-notes.git
```

Cette commande télécharge une copie du dépôt GitHub sur votre ordinateur.

Entrez ensuite dans le dossier du projet :

```bash
cd gestion-notes
```

## 3. Création de l'environnement virtuel

Il est recommandé d'utiliser un environnement virtuel pour isoler les dépendances du projet.

### Windows

Dans PowerShell ou Git Bash :

```bash
python -m venv .venv
```

Activation dans PowerShell :

```powershell
.venv\Scripts\Activate.ps1
```

Activation dans Git Bash :

```bash
source .venv/Scripts/activate
```

### Linux et macOS

Créer l'environnement :

```bash
python3 -m venv .venv
```

L'activer :

```bash
source .venv/bin/activate
```

Lorsque l'environnement est activé, le nom `(.venv)` apparaît généralement au début de la ligne du terminal.

## 4. Installation des dépendances

Mettre à jour pip :

```bash
python -m pip install --upgrade pip
```

Pour utiliser l'interface Web Streamlit :

```bash
python -m pip install --upgrade streamlit
```

Pour exécuter les tests automatisés :

```bash
python -m pip install pytest
```

Remarque : Streamlit et Pytest sont installés séparément dans cette procédure. L'installation de Streamlit est nécessaire pour lancer l'interface Web, mais pas pour utiliser le programme en ligne de commande.

## 5. Lancement du programme en ligne de commande

Pour lancer le programme avec le fichier de données fourni :

```bash
python -m gestion_notes donnees/exemple.csv
```

Le programme affiche les résultats des étudiants, notamment leur classement, leur moyenne et leur mention.

### Exportation des résultats au format CSV

Pour exporter les résultats :

```bash
python -m gestion_notes donnees/exemple.csv --export classement.csv
```

Le fichier `classement.csv` sera généré dans le répertoire courant.

## 6. Lancement de l'interface Web

Pour démarrer l'interface Web :

```bash
streamlit run interface/app.py
```

Streamlit démarre un serveur local et affiche une adresse d'accès, généralement :

```text
http://localhost:8501
```

Ouvrez cette adresse dans votre navigateur pour accéder à l'interface.

Pour arrêter le serveur, retournez dans le terminal et appuyez sur `CTRL + C`.

## 7. Exécution des tests

Pour vérifier le fonctionnement du projet, exécutez :

```bash
python -m pytest
```

Cette commande lance les tests automatisés présents dans le répertoire `tests/`.

## 8. Structure du projet

Le dépôt contient plusieurs répertoires :

- `gestion_notes/` : logique métier et fonctionnalités principales.
- `interface/` : interface Web Streamlit.
- `donnees/` : fichiers de données de démonstration.
- `tests/` : tests automatisés.
- `outils/` : scripts et outils complémentaires.
- `site/` : ressources liées au site du projet.

## 9. Problèmes fréquents

### La commande Python n'est pas reconnue

Vérifiez que Python est installé et accessible depuis le terminal.

Sous Windows, essayez