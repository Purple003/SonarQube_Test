# Rapport de TP : Analyse de la Qualité Logicielle avec SonarQube

Ce document présente le compte-rendu du travail pratique portant sur l'analyse statique de code et la qualité logicielle du projet **Smart House** en utilisant **SonarQube**.

## 1. Objectif

L'objectif de ce TP est de mettre en place un environnement d'analyse de code continu pour détecter les bugs, les vulnérabilités et les "code smells" (mauvaises pratiques) dans une application existante (Smart House), composée d'un backend Spring Boot et d'un frontend Angular.

## 2. Environnement et Outils

Les outils suivants ont été utilisés pour réaliser ce TP :
*   **SonarQube Community Edition** (exécuté via Docker) : Serveur d'analyse de qualité.
*   **SonarScanner** : Outil permettant de scanner le code source et d'envoyer les rapports au serveur SonarQube.
*   **Docker** : Pour la conteneurisation du serveur SonarQube et de la base de données.

## 3. Configuration du Projet (`sonar-project.properties`)

La configuration de l'analyseur a été définie dans le fichier `sonar-project.properties` à la racine du projet :

```properties
sonar.projectKey=smart-house
sonar.sources=.
sonar.host.url=http://localhost:9000
sonar.login=sqa_1422b68731c07a0849935dfc1f4651e2f55b67d1
sonar.exclusions=**/*.java
```

*Note : Les fichiers Java ont été exclus de cette analyse spécifique (`sonar.exclusions=**/*.java`) pour se concentrer sur les autres aspects (Frontend/Web) ou pour des raisons de configuration spécifique au TP.*

## 4. Résultats de l'Analyse

### 4.1. Vue d'ensemble (Dashboard)

L'analyse initiale du projet montre que la **Quality Gate** est **PASSED** (Validée).

![Tableau de bord SonarQube](screenshots/dashboard_sonar.png)
*(Veuillez placer votre capture du dashboard général ici : status Passed, métriques principales)*

**Synthèse des métriques :**
*   **Bugs** : 3 (Note C)
*   **Vulnérabilités** : 0 (Note A)
*   **Code Smells** : 3 (Note A)
*   **Hotspots Reviewed** : 0.0% (Note E)
*   **Couverture de code** : 0.0% (Non configurée pour ce run)

### 4.2. Analyse détaillée des problèmes (Issues)

En naviguant dans l'onglet "Issues", nous avons pu identifier des points d'amélioration spécifiques.

![Détail des Issues SonarQube](screenshots/issues_sonar.png)
*(Veuillez placer votre capture de la liste des issues ici)*

#### Problèmes identifiés :

1.  **Code Smells (CSS)** :
    *   **Problème** : *Unexpected empty source* dans `app.component.css`, `categories.component.css`, et `navbar.component.css`.
    *   **Explication** : Des fichiers ou blocs CSS sont vides, ce qui alourdit inutilement le projet sans apporter de style. Il est recommandé de les supprimer ou de les remplir.

2.  **Bugs (HTML/Accessibilité)** :
    *   **Problème** : *Add either an 'id' or a 'scope' attribute to this <th> tag* dans `categories.component.html`.
    *   **Explication** : Il s'agit d'un problème de conformité aux normes d'accessibilité (WCAG). Les balises d'en-tête de tableau `<th>` sans attribut `scope` ou `id` rendent la navigation difficile pour les lecteurs d'écran.

## 5. Conclusion

Le projet *Smart House* respecte les critères de qualité de base définis dans la Quality Gate par défaut de SonarQube. Cependant, l'analyse a permis de mettre en lumière des dettes techniques mineures (fichiers CSS vides) et des problèmes d'accessibilité dans le code HTML. La correction de ces anomalies est rapide et permettrait d'améliorer la maintenabilité et l'accessibilité de l'application.
