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

Le DSN Sentry et la clé Django se lisent dans les variables d'environnement `SENTRY_DSN` et `DJANGO_SECRET_KEY`. Sans DSN, l'application démarre et Sentry reste inactif. Le workflow est conservé dans `lab-ci-cd/.github` : il ne se lance pas depuis ce sous-dossier.
