# Trunk-Based Development (TBD) Workflow

Ce document décrit le workflow **Trunk-Based Development (TBD)** utilisé pour gérer les branches du projet et les versions.

## Branche principale

1. **`main`** :
   - Contient le code stable prêt pour un déploiement en production.
   - Chaque commit dans cette branche doit être une version stable et testée du projet.

## Feature branches

Les **feature branches** sont utilisées pour développer de nouvelles fonctionnalités. Elles sont créées directement à partir de `main` et fusionnées dans `main` dès que le travail est terminé et que la fonctionnalité est prête.

- Créer une branche de fonctionnalité :
  ```bash
  git checkout main
  git checkout -b feature/<feature-name>
  ```

- Finir une branche de fonctionnalité et la fusionner dans `main` :
  ```bash
  git checkout main
  git merge feature/<feature-name>
  git push origin main
  ```

Les branches de fonctionnalité doivent être **de courte durée** (en général, elles sont fusionnées dans la journée ou dans les 24 heures).

## Tests et intégration continue

Avant de fusionner une fonctionnalité dans `main`, il est important de s'assurer que les tests unitaires et d'intégration passent. Le processus d'intégration continue (CI) vérifie la validité de chaque commit sur `main` :

1. **Tests automatiques** : Chaque commit déclenche une suite de tests (unitaires, d'intégration, etc.).
2. **Mise à jour continue** : Le code doit être régulièrement fusionné pour éviter des divergences trop importantes et des conflits complexes.

## Déploiement

Dès qu'une fonctionnalité est fusionnée dans `main`, elle est prête pour être déployée en production. Ce processus de **déploiement continu** se produit de manière fréquente, chaque commit pouvant être une nouvelle version en production.

Le déploiement peut être automatisé avec un pipeline CI/CD, ce qui permet de déployer le code directement depuis la branche `main`.

---

## Trunk-Based Development Diagram

Voici un diagramme pour illustrer le workflow **Trunk-Based Development (TBD)** :

```mermaid
graph TD;
    A[main] --> B[feature/*];
    B --> A;
    A --> C[CI pipeline];
    C --> A;
    A --> D[deploy to production];
    D --> A;
```

---

### Points clés de TBD :
- **Branche unique** : Il n'y a qu'une seule branche principale (`main`), et toutes les fonctionnalités y sont fusionnées fréquemment.
- **Branches de fonctionnalité courtes** : Les branches de fonctionnalité sont très temporaires et doivent être fusionnées dans `main` rapidement.
- **Tests automatiques** : Chaque commit dans `main` déclenche un pipeline CI/CD, garantissant que le code est constamment testé.
- **Déploiement continu** : Dès que du code est fusionné dans `main`, il peut être déployé directement en production grâce à des processus automatisés.

---

Ce processus favorise une **intégration rapide**, une **livraison continue** et une **maintenance simplifiée** tout en réduisant le risque d'accumulation de bugs ou de conflits importants.