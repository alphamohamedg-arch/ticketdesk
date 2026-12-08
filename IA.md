# Utilisation de l'IA

- **Outil utilisé :** Copilot CLI / Copilot SDK dans VS Code
- **Prompt demandé :** « Propose une architecture CI/CD pour une petite API de tickets. »
- **Résumé de la réponse :** séparer les environnements, exécuter les tests sur chaque modification, ajouter les contrôles qualité et sécurité, puis déployer progressivement.
- **Hypothèses non justifiées :**
  1. Coût : une architecture managée peut être trop coûteuse pour le labo.
  2. Taille : l'API est actuellement petite et ne nécessite pas une plateforme distribuée.
  3. Sécurité : l'utilisation de secrets, les rôles et les environnements doivent être adaptés aux contraintes réelles.
  4. Contraintes du labo : le rendu local ne fournit ni serveur, ni accès cloud, ni budget.
- **Approche proposée :** utiliser GitHub Actions, les tests unitaires, un registre optionnel, puis un déploiement uniquement après validation explicite.
