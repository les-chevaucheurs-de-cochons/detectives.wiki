# Page principale du projet

Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate.

---

## Infos

### Membres du groupe
- Étudiant 1 — ROGER  
- Étudiant 2 — DUCAMP  
- Étudiant 3 — ROEVROS  

### Sujet du groupe
Développement d’une application Python permettant de gérer des enquêtes criminelles.  
L’application permet de créer des affaires, d’y associer des suspects, des armes et des lieux, et de visualiser les liens entre différentes affaires via une interface graphique (GUI) et une interface en ligne de commande (CLI).

---

## Validations individuelles

- [Validation Étudiant 1 – ROGER](./Validation_Etudiant1.md)  
- [Validation Étudiant 2 – DUCAMP](./Validation_Etudiant2.md)  
- [Validation Étudiant 3 – ROEVROS](./Validation_Etudiant3.md)

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges
*(+) Exprime un besoin client de manière claire et précise.*

Le cahier des charges décrit les fonctionnalités attendues de l’application, les entités à gérer (affaires, suspects, armes, lieux), les relations entre ces entités, ainsi que les contraintes techniques (Python, SQLite, interface graphique et interface console).

[Lien vers le cahier des charges](./Cahier_des_charges.md)

#### Fournir le texte de la conversation réalisée avec le chatbot !
La conversation avec le chatbot a été utilisée pour clarifier le besoin, structurer les fonctionnalités et vérifier la cohérence globale du projet avant le développement.

→ [Échange avec le bot](https://chatgpt.com/g/g-p-690c82e7de60819185f7d83a3dabd6f4)

---

### 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes
*(++) Les diagrammes UML sont corrects et répondent au besoin.*

Les diagrammes de classes représentent les entités principales du projet (Affaire, Suspect, Arme, Lieu), leurs attributs, ainsi que les relations entre elles.  
Ils ont servi de base pour l’implémentation et ont été ajustés afin de rester cohérents avec le code final.

#### 2.2 EPIC / User stories
*(+) L’application est découpée en EPIC et User Stories.*

Le projet a été structuré en grandes fonctionnalités (gestion des affaires, gestion des entités liées, visualisation, filtrage), chacune découpée en tâches plus petites et progressives.

[Lien vers EPIC / User stories](./EPIC_User_stories.md)

#### 2.3 Application obtenue
*(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).*

L’application finale permet une gestion complète des enquêtes et propose à la fois une interface graphique intuitive et un outil CLI fonctionnel pour l’analyse.

---

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques
*(+) Respect des bonnes pratiques : choix des variables, style PEP8, structures de contrôle claires, mise en page…*

Le code est structuré en modules distincts (backend, GUI, CLI), avec des classes claires et des responsabilités bien séparées.

#### 3.2 IDE et Linter
*(+) Utilisation d’un IDE avec un linter adéquatement configuré.*

Le projet a été développé avec Visual Studio Code, facilitant la lisibilité du code, la navigation dans le projet et la détection d’erreurs.

#### 3.3 MVP
*(+) Un MVP a été réalisé.*

Un premier prototype fonctionnel a été développé rapidement avec la base de données, la gestion des affaires et une interface CLI minimale.

#### 3.4 Interface console
*(+++) Programme Python interactif avec interface en ligne de commande claire et documentée.*

L’interface CLI permet de créer, modifier, supprimer et filtrer les affaires, ainsi que d’analyser les liens entre elles.

#### 3.5 Cohérence
*(+) Le code correspond aux diagrammes de classes.*

Les classes et méthodes implémentées respectent la modélisation définie dans les diagrammes UML.

#### 3.6 Interface GUI
*(+++) Programme Python interactif avec interface graphique claire et ergonomique.*

L’interface graphique affiche les affaires sous forme de post-it sur un mur d’enquête, avec des liens visuels entre les affaires partageant des éléments communs.

#### 3.7 Fichiers
*(++) Manipulation de fichiers.*

Le projet utilise plusieurs fichiers et modules (backend, GUI, CLI, tests) ainsi qu’une base de données SQLite pour la persistance des données.

#### 3.8 Qualité
*(+++) Application de qualité : technique, stable, sans bug.*

L’application est stable, les fonctionnalités principales sont opérationnelles et les données sont correctement enregistrées.

---

### 4. Valider le code produit

#### 4.1 Testing
*(++) Tests réalisés, politique de tests et code coverage.*

Des tests unitaires ont été mis en place afin de vérifier les comportements critiques des classes métier et les règles de validation des données.

---

### 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet
*(++) Lister ce que vous avez réalisé ou non pour chacune des étapes d’un projet informatique :*

1. Analyse  
Analyse du besoin et identification des entités et fonctionnalités principales.

2. Planning  
Organisation du travail par étapes, du MVP à la version finale.

3. Design  
Conception des diagrammes UML et ajustements durant le développement.

4. Développement  
Implémentation progressive du backend, puis du CLI et de la GUI.

5. Testing  
Tests unitaires et tests manuels via les interfaces.

6. Déploiement  
L’application peut être lancée localement en mode CLI ou GUI.

7. Maintenance  
Structure modulaire permettant des évolutions futures.

8. Évaluation  

---

Dernière mise à jour : ![last update](https://img.shields.io/badge/last_update-2025--12--28-blue)
