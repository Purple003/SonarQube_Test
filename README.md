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


## 4. Résultats de l'Analyse

### 4.1. Vue d'ensemble (Dashboard)

L'analyse initiale du projet montre que la **Quality Gate** est **PASSED** (Validée).

<img width="1813" height="803" alt="image" src="https://github.com/user-attachments/assets/011fec9c-e649-4f20-a5db-7a9f631cd57c" />


**Synthèse des métriques :**
*   **Bugs** : 3 (Note C)
*   **Vulnérabilités** : 0 (Note A)
*   **Code Smells** : 3 (Note A)
*   **Hotspots Reviewed** : 0.0% (Note E)
*   **Couverture de code** : 0.0% (Non configurée pour ce run)

### 4.2. Analyse détaillée des problèmes (Issues)

En naviguant dans l'onglet "Issues", nous avons pu identifier des points d'amélioration spécifiques.

<img width="1814" height="756" alt="image" src="https://github.com/user-attachments/assets/f2c0620c-4162-4b7a-b4aa-8793787693ea" />

