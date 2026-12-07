## Résumé

Site web d'Orange County Lettings

[![Documentation Status](https://app.readthedocs.org/projects/oc-lettings-myadsp/badge/?version=latest)](https://oc-lettings-myadsp.readthedocs.io/en/latest/)

- Site en production : https://oc-lettings-tjyc.onrender.com/
- Documentation technique complète : https://oc-lettings-myadsp.readthedocs.io

## Développement local

### Prérequis

- Compte GitHub avec accès en lecture à ce repository
- Git CLI
- SQLite3 CLI
- Interpréteur Python, version 3.11
- Pour le déploiement : comptes Docker Hub, Render et Sentry

Dans le reste de la documentation sur le développement local, il est supposé que la commande `python` de votre OS shell exécute l'interpréteur Python ci-dessus (à moins qu'un environnement virtuel ne soit activé).

### macOS / Linux

#### Cloner le dépôt

- `cd /path/to/put/project/in`
- `git clone https://github.com/myriamdesporte/OC-Lettings.git`

#### Créer l'environnement virtuel

- `cd /path/to/OC-Lettings`
- `python -m venv venv`
- `apt-get install python3-venv` (Si l'étape précédente comporte des erreurs avec un paquet non trouvé sur Ubuntu)
- Activer l'environnement `source venv/bin/activate`
- Confirmer que la commande `python` exécute l'interpréteur Python dans l'environnement virtuel
`which python`
- Confirmer que la version de l'interpréteur Python est la version 3.11 `python --version`
- Confirmer que la commande `pip` exécute l'exécutable de l'environnement virtuel, `which pip`
- Pour désactiver l'environnement, `deactivate`

#### Exécuter le site

- `cd /path/to/OC-Lettings`
- `source venv/bin/activate`
- `pip install --requirement requirements.txt`
- `cp env.example .env` (à faire une seule fois ; les variables sont décrites dans `env.example` et dans la [documentation](https://oc-lettings-myadsp.readthedocs.io/fr/latest/))
- `python manage.py runserver`
- Aller sur `http://localhost:8000` dans un navigateur
- Confirmer que le site fonctionne et qu'il est possible de naviguer (vous devriez voir plusieurs profils et locations).

#### Linting

- `cd /path/to/OC-Lettings`
- `source venv/bin/activate`
- `flake8`

#### Tests unitaires et couvertures

- `cd /path/to/OC-Lettings`
- `source venv/bin/activate`
- `pytest --cov` (échoue si la couverture est inférieure à 80 %)
- Rapport HTML : `pytest --cov --cov-report=html`, puis ouvrir `htmlcov/index.html`

#### Base de données

- `cd /path/to/OC-Lettings`
- Ouvrir une session shell `sqlite3`
- Se connecter à la base de données `.open oc-lettings-site.sqlite3`
- Afficher les tables dans la base de données `.tables`
- Afficher les colonnes dans la table des profils, `pragma table_info(profiles_profile);`
- Lancer une requête sur la table des profils : `select user_id, favorite_city from profiles_profile where favorite_city like 'B%';`
- `.quit` pour quitter

#### Panel d'administration

- Aller sur `http://localhost:8000/admin`
- Se connecter avec les identifiants du compte administrateur de démonstration fournis pour le projet :
  - Utilisateur : admin
  - Mot de passe : Abc1234!

#### Surveillance avec Sentry et journalisation

Mise en place de Sentry :

- Renseigner le DSN du projet dans la variable `SENTRY_DSN` du fichier `.env`
- Relancer le serveur : `python manage.py runserver`

Fonctionnement des logs (module `logging`, configuré dans `LOGGING` de `oc_lettings_site/settings.py`) :

- Les logs sont affichés dans la console (niveau `LOG_LEVEL` pour les apps `lettings`, `profiles` et `oc_lettings_site`, `WARNING` pour Django)
- Logs `INFO` et plus : envoyés dans l'onglet **Logs** de Sentry et joints aux erreurs
- Logs `ERROR` et plus, et exceptions non gérées : créent une **issue** dans Sentry
- Sentry n'est jamais activé pendant les tests (`pytest`)

Vérifier l'intégration (uniquement avec `DJANGO_DEBUG=True`) :

- Aller sur `http://localhost:8000/sentry-debug/` : la page provoque volontairement une erreur (division par zéro)
- Une issue `ZeroDivisionError` et un log `Sentry test` apparaissent dans Sentry après quelques secondes

### Windows

Utilisation de PowerShell, comme ci-dessus sauf :

- Pour activer l'environnement virtuel, `.\venv\Scripts\Activate.ps1`
- Remplacer `which <my-command>` par `(Get-Command <my-command>).Path`

## Déploiement

### Fonctionnement général

Le pipeline CI/CD GitHub Actions (`.github/workflows/ci-cd.yml`) se lance à chaque `git push` :

1. **Lint et tests** (toutes les branches) : installation de Python 3.11 et des dépendances, `flake8`, puis `pytest --cov` (échec si la couverture est inférieure à 80 %).
2. **Conteneurisation** (branche `master` uniquement, si l'étape 1 a réussi) : construction de l'image Docker (`Dockerfile`) et envoi sur Docker Hub avec deux tags : le hash du commit et `latest`.
3. **Déploiement** (branche `master` uniquement, si l'étape 2 a réussi) : appel du *deploy hook* de Render, qui récupère l'image du commit sur Docker Hub et la met en service.

Sur les autres branches, seule l'étape 1 est exécutée.

### Mise en place (une seule fois) :

1. Dans GitHub (Settings > Secrets and variables > Actions), créer les secrets :
   - `DOCKERHUB_USERNAME` : nom d'utilisateur Docker Hub
   - `DOCKERHUB_TOKEN` : *access token* Docker Hub (droits *Read & Write*)
2. Pousser sur `master` pour créer l'image `<utilisateur>/oc-lettings` sur Docker Hub
3. Sur Render : **New > Web Service > Existing image**, image `docker.io/<utilisateur>/oc-lettings:latest`, offre *Free*, puis dans **Environment** ajouter :
   - `DJANGO_SECRET_KEY` : clé longue et aléatoire
   - `DJANGO_DEBUG` : `False`
   - `SENTRY_DSN` : DSN du projet Sentry
   - `SENTRY_ENVIRONMENT` : `production`
4. Dans le service Render, **Settings** : copier l'URL du **Deploy Hook** et l'ajouter dans le secret GitHub `RENDER_DEPLOY_HOOK_URL`. Vérifier que le déploiement automatique (*Auto-Deploy*) est désactivé : seul le pipeline déclenche les déploiements.

### Déployer

- Pousser ou fusionner un commit sur `master`
- Suivre le pipeline dans l'onglet **Actions** de GitHub, puis le déploiement dans l'onglet **Events** du service Render
- Aller sur https://oc-lettings-tjyc.onrender.com/ et confirmer que le site fonctionne (CSS et panel d'administration compris)


### Conteneurisation

Lancer le site en local depuis l'image Docker Hub (sur `http://localhost:8000`) :

```bash
docker run --rm -p 8000:8000 -e DJANGO_SECRET_KEY=change-me <utilisateur>/oc-lettings:latest
```

Remplacer <utilisateur> par le nom d'utilisateur Docker Hub (le même que le secret `DOCKERHUB_USERNAME`).

> **Mac avec puce Apple (M1, M2, M3...)** : le pipeline construit l'image pour des processeurs amd64.
> Ajouter `--platform linux/amd64` après `--rm` :
>
> ```bash
> docker run --rm --platform linux/amd64 -p 8000:8000 -e DJANGO_SECRET_KEY=change-me <utilisateur>/oc-lettings:latest
> ```

Pour une version précise, remplacer `latest` par le hash du commit. Pour activer Sentry, ajouter `-e SENTRY_DSN=<dsn>`.

## Documentation

### Consulter la documentation

La documentation est publiée sur [Read the Docs](https://oc-lettings-myadsp.readthedocs.io/en/latest/) et reconstruite
automatiquement à chaque `git push`. Ses sources se trouvent dans `doc/source` et sa configuration dans `.readthedocs.yaml`. 

Pour la générer en local :

- `cd /path/to/OC-Lettings`
- `source venv/bin/activate`
- `pip install --requirement doc/requirements.txt` (Sphinx, thème Read the Docs et dépendances nécessaires à la génération de la documentation)
- `sphinx-build -W -b html doc/source doc/build/html` (`-W`: un avertissement fait échouer la commande)
 ou, sous macOS / Linux, avec le `Makefile` fourni : `cd doc`, puis `make build SPHINXOPTS=-W` (`make clean` pour repartir de zéro)
- Ouvrir `doc/build/html/index.html` dans un navigateur
