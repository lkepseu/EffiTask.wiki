# Git Flow - Workflow de Développement

Ce document décrit le workflow Git Flow utilisé pour gérer les branches et les versions du projet.

## Branches principales

1. **`main`** :
   - Contient le code stable prêt à être déployé en production.
   - Chaque commit dans cette branche doit être une version stable du projet.

2. **`develop`** :
   - Contient les derniers changements validés et les nouvelles fonctionnalités.
   - La branche de développement à partir de laquelle les nouvelles fonctionnalités et corrections sont intégrées.

## Branches de fonctionnalité (Feature)

Les branches **feature** sont utilisées pour développer de nouvelles fonctionnalités. Elles sont créées à partir de `develop` et fusionnées dans `develop` lorsque le travail est terminé.

- Créer une branche de fonctionnalité :
  ```bash
  git flow feature start <nom-feature>
  ```

- Terminer la branche de fonctionnalité :
  ```bash
  git flow feature finish <nom-feature>
  ```

## Branches de version (Release)

Les branches **release** sont utilisées pour préparer les nouvelles versions. Elles sont créées à partir de `develop` et fusionnées dans `main` et `develop` une fois la version prête.

- Créer une branche de version :
  ```bash
  git flow release start <nom-release>
  ```

- Terminer une branche de version (fusionner dans `main` et `develop`) :
  ```bash
  git flow release finish <nom-release>
  ```

## Branches de correction de bugs (Hotfix)

Les branches **hotfix** sont utilisées pour corriger des bugs en production. Elles sont créées à partir de `main` et fusionnées dans `main` et `develop` après la correction.

- Créer une branche de correction de bug :
  ```bash
  git flow hotfix start <nom-hotfix>
  ```

- Terminer une branche de correction de bug (fusionner dans `main` et `develop`) :
  ```bash
  git flow hotfix finish <nom-hotfix>
  ```

## Diagramme Git Flow

Voici un diagramme pour illustrer le flux de travail Git Flow :

```mermaid
graph TD;
    A[main] --> B[develop];
    B --> C[feature/*];
    C --> B;
    B --> D[release/*];
    D --> A;
    D --> B;
    A --> E[hotfix/*];
    E --> A;
    E --> B;
