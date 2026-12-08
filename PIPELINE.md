# Pipeline TicketDesk

```text
Commit local
  -> Push vers GitHub
  -> Déclenchement de GitHub Actions
  -> Checkout du dépôt
  -> Installation de Python 3.13
  -> Tests unitaires
  -> Résultat vert ou rouge
  -> Revues / déploiement (étape future)
```

| Étape | Automatisée aujourd'hui ? | Outil ou séance |
|---|---|---|
| Commit et push | Partiellement | Git / GitHub |
| Lint (style, syntaxe) | Non | Séance dédiée ou `ruff` |
| Tests unitaires | Oui | Python `unittest` / GitHub Actions |
| Build d'une image | Non | Docker |
| Scan de sécurité | Non | Dependabot, CodeQL ou Trivy |
| Déploiement staging / prod | Non | GitHub Actions / plateforme de déploiement |
| Supervision | Non | Sentry, Prometheus ou Grafana |
