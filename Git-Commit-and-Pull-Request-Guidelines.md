# Bonnes pratiques de gestion des commits et des pull requests

## Commits
- **Soyez clair et précis :** Les messages de commit doivent décrire ce que le commit accomplit et pourquoi.
- **Format recommandé :** Suivez la convention des [commits conventionnels](https://www.conventionalcommits.org/).
- **Commits atomiques :** Chaque commit doit être indépendant et traiter un seul sujet.
- **Pas de fichiers inutiles :** Ne pas inclure de fichiers temporaires ou de build dans les commits.

## Pull Requests
- **Petites PRs spécifiques :** Créez des PRs petites et ciblées pour faciliter la revue.
- **Description complète :** Ajoutez une description détaillée et des liens vers les issues.
- **Revue de code :** Chaque PR doit être revue par au moins un autre membre avant d’être fusionnée.
- **Tests :** Assurez-vous que tous les tests sont passés et couverts avant de soumettre une PR.
- **Fusion propre :** Utilisez `rebase` pour un historique linéaire ou `squash` pour combiner les commits.

## Exemples de messages de commit
- `feat(user-auth): ajout de la fonctionnalité de connexion avec Google`
- `fix(ui): correction du bug d'affichage sur la page d'accueil`
- `docs(readme): mise à jour de la section des dépendances`

## Politique de fusion
- **Rebase avant de fusionner :** Gardez un historique de commit propre en utilisant `git rebase`.
- **Squash vs Merge Commit :** Utilisez `squash` pour des PRs avec de nombreux petits commits, sinon fusionnez avec un commit classique.

## Rappels
- **Utilisez les labels et assignez des reviewers** pour chaque PR.
- **Ne fusionnez pas de PR avec des tests échoués**.
