# TaskFlow API — Dépôt fil rouge (R5.Real.07)

API REST minimale de gestion de tâches écrite avec **Python / FastAPI** et **SQLAlchemy** (compatible PostgreSQL en production et SQLite pour les tests locaux).

Ce dépôt sert de support aux **TP 1, TP 2 et TP 3** du module *R5.Real.07 — Automatisation de la chaîne de production*.

## Endpoints disponibles

| Méthode | Chemin | Description |
| :--- | :--- | :--- |
| `GET` | `/health` | Vérifie la disponibilité de l'API et de la base de données |
| `GET` | `/version` | Retourne la version courante (`APP_VERSION`) |
| `GET` | `/tasks` | Liste toutes les tâches |
| `POST` | `/tasks` | Crée une nouvelle tâche |
| `GET` | `/tasks/{id}` | Récupère une tâche par son identifiant |
| `PATCH` | `/tasks/{id}` | Met à jour une tâche (titre, description, statut `done`) |
| `DELETE` | `/tasks/{id}` | Supprime une tâche |

## Exécution locale (sans Docker)

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## Lancer les tests et le linter

```bash
pytest --cov=app --cov-report=term-missing
ruff check .
ruff format --check .
```
