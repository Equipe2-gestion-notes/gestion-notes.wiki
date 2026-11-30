# Installation et lancement de Gestion-Notes

## 1. **Présentation**

Gestion-Notes est une application Python permettant de gérer et de traiter des notes académiques.

Elle permet notamment de :
- Lire les données des étudiants depuis un fichier CSV.
- Calculer les moyennes.
- Classer les étudiants selon leurs résultats.
- Attribuer des mentions.
- Exporter les résultats dans un fichier CSV.

Le projet propose deux modes d'utilisation :
- Une interface en ligne de commande (CLI).
- Une interface web développée avec Streamlit (en cours d'évolution).

## 2. **Prérequis**

Avant de commencer, assurez-vous d'avoir installé :

- Python.
- Git.
- Un terminal (Git Bash, PowerShell ou terminal Linux).
- Un navigateur web pour utiliser l'interface Streamlit.

Pour vérifier que Python et Git sont installés, exécutez :

```bash
python --version
git --version
```

Ces commandes affichent les versions installées.

## 3. **Récupérer le projet**

Ouvrez un terminal et exécutez :

```bash
git clone https://github.com/Equipe2-gestion-notes/gestion-notes.git
```

Cette commande télécharge le dépôt GitHub sur votre ordinateur, avec son historique Git.

Entrez ensuite dans le dossier du projet :

```bash
cd gestion-notes
```

Toutes les commandes suivantes doivent être exécutées depuis la racine du projet, c'est-à-dire le dossier `gestion-notes`.

## 4. **Créer un environnement virtuel**

Il est recommandé d'utiliser un environnement virtuel pour isoler les dépendances du projet.

Créez-le avec :

```bash
python -m venv .venv
```

Activez ensuite l'environnement.

**Sur Windows avec Git Bash :**

```bash
source .venv/Scripts/activate
```

**Sur Windows avec PowerShell :**

```powershell
.venv\Scripts\Activate.ps1
```

**Sur Linux ou macOS :**

```bash
source .venv/bin/activate
```

Lorsque l'environnement est activé, le terminal affiche généralement `(.venv)`.

## 5. **Installer Streamlit**

Pour utiliser l'interface web, installez Streamlit :

```bash
python -m pip install --upgrade streamlit
```

Cette bibliothèque permet de construire et d'exécuter l'interface web de l'application directement en Python.

Remarque : cette installation concerne l'interface web. L'utilisation de la version CLI ne nécessite pas Streamlit.

## 6.** Lancer l'application en ligne de commande (CLI)**

Depuis la racine du projet, exécutez :

```bash
python -m gestion_notes donnees/exemple.csv
```

Cette commande lance le programme avec le fichier de données d'exemple.

Elle affiche notamment :
- Le classement des étudiants.
- Leurs moyennes.
- Leurs mentions.

### Exporter les résultats

Pour générer un fichier CSV contenant le classement :

```bash
python -m gestion_notes donnees/exemple.csv --export classement.csv
```

Le fichier `classement.csv` sera créé à la racine du projet.

## 7. **Lancer l'interface web**

Pour démarrer l'interface graphique, exécutez :

```bash
streamlit run interface/app.py
```

Streamlit démarre un serveur local et affiche une adresse similaire à :

```text
http://localhost:8501
```

Ouvrez cette adresse dans votre navigateur si la page ne s'ouvre pas automatiquement.

Vous pourrez alors accéder au tableau de bord de Gestion-Notes.

Pour arrêter le serveur, retournez dans le terminal et utilisez :

```text
CTRL + C
```

## 8. **Exécuter les tests**

Le projet contient des tests automatisés avec pytest.

Si pytest n'est pas encore installé dans votre environnement :

```bash
python -m pip install pytest
```

Pour lancer les tests :

```bash
python -m pytest
```

Cette commande exécute les tests du projet et indique si les fonctionnalités vérifiées fonctionnent correctement.

## 9.** Structure du projet**

```text
gestion-notes/
│
├── gestion_notes/       # Logique métier de l'application
├── interface/           # Interface web Streamlit
├── donnees/             # Fichiers de données CSV
├── tests/               # Tests automatisés
├── outils/              # Scripts utilitaires
├── site/                # Site web statique
├── pyproject.toml       # Configuration du projet Python
├── README.md            # Présentation générale
└── EQUIPE.md            # Informations sur l'équipe
```

## 10. Problèmes fréquents

**Python n'est pas reconnu**

Vérifiez que Python est correctement installé et ajouté au PATH de votre système.

**Streamlit n'est pas reconnu**

Vérifiez que l'environnement virtuel est activé et exécutez :

```bash
python -m pip install streamlit
```

**Le fichier CSV est introuvable**

Vérifiez que vous êtes bien à la racine du projet et que le fichier demandé existe dans le dossier `donnees/`.

**Le port 8501 est déjà utilisé**

Arrêtez l'autre serveur Streamlit ou utilisez un autre port :

```bash
streamlit run interface/app.py --server.port 8502
```

## 11. **Contribution au projet**

Chaque membre doit travailler sur sa propre branche, effectuer ses commits et envoyer ses modifications sur GitHub.

Les modifications destinées à la branche `develop` doivent passer par une Pull Request et respecter les règles de revue du dépôt.

Consultez `CONTRIBUTING.md` pour connaître les conventions de contribution de l'équipe.

---

**Projet : Gestion-Notes**

Dépôt GitHub : https://github.com/Equipe2-gestion-notes/gestion-notes.git