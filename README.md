# TP DevOps

Manal Lakhmamra, cycle ingénieur IABD, EIGSI Casablanca.

| TP | Sujet |
|---|---|
| [TP-Git](TP-Git/) | Gestion de versions avec Git (commits et branches) |
| [lab-ci-cd](lab-ci-cd/) | Application Django conteneurisée, test bloquant dans GitHub Actions, Gunicorn, suivi des erreurs avec Sentry |

## Exécution du lab

```bash
cd lab-ci-cd
docker compose build
docker compose run web python manage.py test
docker compose up
```

Remplacez le DSN Sentry et `SECRET_KEY` dans `core/settings.py`. Le workflow est conservé dans `lab-ci-cd/.github` : il ne se lance pas depuis ce sous-dossier.
