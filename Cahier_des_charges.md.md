# 📁 Cahier des charges – Projet Python
## 🕵️‍♂️ Logiciel de gestion des enquêtes criminelles

---

## 1. 📌 Contexte et définition du problème

Le projet vise à concevoir une application de gestion d’enquêtes criminelles destinée à des enquêteurs souhaitant centraliser et visualiser les informations relatives à leurs affaires.  
Actuellement, les données (preuves, suspects, dates, lieux) sont dispersées sur des supports papier ou numériques non reliés, rendant difficile la corrélation des éléments entre plusieurs dossiers.  
Le but est de fournir un outil clair, interactif et fiable pour analyser les liens entre affaires et faciliter le suivi des enquêtes.

L’application devra proposer deux modes d’utilisation :
- 🖼️ Une interface graphique intuitive et visuelle (type “mur d’enquête”).
- 💻 Une interface en ligne de commande destinée aux analystes et à l’automatisation.

---

## 2. 🎯 Objectifs du projet

### 🎯 Objectif principal
Développer un logiciel de gestion et d'analyse d’enquêtes criminelles permettant de visualiser, interroger et manipuler les données d’affaires de façon cohérente et intuitive.

### 🎯 Objectifs secondaires
- Centraliser les données d’enquêtes (suspects, lieux, preuves, liens entre affaires).
- Offrir deux modes d’interaction complémentaires : graphique et ligne de commande.
- Simplifier la recherche et la corrélation d’informations.
- Optimiser la lisibilité et la collaboration entre enquêteurs.

### ⭐ Bénéfices attendus
- Gain de temps pour les équipes d’investigation.
- Meilleure cohérence des informations.
- Réduction des erreurs et des doublons dans la gestion des dossiers.

---

## 3. 🧭 Périmètre et limites

### ✔️ Inclus dans le projet
- Conception du moteur de gestion des enquêtes (modèle de données et relations).
- Développement de l’interface graphique et de l’interface ligne de commande.
- Gestion des utilisateurs et rôles (enquêteur, analyste, administrateur).
- Sauvegarde et chargement des données.

### ❌ Exclus du projet
- Intégration avec des bases de données externes de la police.
- Ajout des preuves (images).
- Fonctionnalités mobiles (la version cible est pour bureau uniquement).

### 👥 Utilisateurs cibles
- Enquêteurs de terrain.
- Analystes criminels.
- Administrateurs du commissariat.

---

## 4. 🔧 Fonctionnalités attendues

### Tableau comparatif des fonctionnalités GUI vs CLI

| 🗂️ Catégorie | 🖼️ Interface graphique | 💻 Interface ligne de commande (CLI) |
|--------------|------------------------|---------------------------------------|
| **Affichage** | Tableau visuel des affaires sous forme de “post-it” avec infos principales (lieu, date, statut, suspects, armes). | Réponse textuelle aux requêtes sur les affaires, suspects ou armes. |
| **Visualisation des liens** | Lignes rouges entre affaires liées (suspect/arme/lieu commun). Graphe interactif. | Commande « lien » affichant les relations entre affaires. |
| **Navigation** | Zoom, déplacement, filtres, recherche, couleurs selon statut (en cours, classée, urgente). | Commandes de recherche et de filtrage par mots-clés. |
| **Gestion CRUD** | Créer, modifier, supprimer et classer les affaires. | Commandes pour ajouter/modifier des données via instructions textuelles. |
| **Analyse** | Panneau détaillé expliquant les liens, mode “analyse” pour surligner les corrélations fréquentes. | Génération de rapports textuels (corrélations, statistiques). |
| **Sécurité** | Authentification, rôles, sauvegarde automatique. | Connexion par identifiant, droits restreints selon rôle. |

---

## 5. ⚙️ Contraintes techniques et autres

- **Langage principal :** Python (version ≥ 3.10).
- **Librairies possibles :**
    - 🖼️ Tkinter pour l’interface graphique
    - 🗄️ SQLite pour les données
- **Performance :** L’application doit charger et afficher jusqu’à 20 – 30 affaires sans ralentissement notable.
- **Environnement cible :** Windows/Linux poste de bureau.
- **Contraintes temporelles :** livraison prévue en 3 phases (prototype CLI, ajout GUI, finalisation).

---

## 6. 🗄️ Données, stockage et intégration

### 📚 Types de données
- **Enquête :** titre, date, lieu, statut, description.
- **Suspect :** nom, prénom, âge, relations.
- **Preuve :** type, description, lien avec une affaire.
- **Arme, lieu, agent :** entités secondaires liées aux enquêtes.

### 💾 Stockage envisagé
- Base **SQLite** pour le prototypage.
- Sauvegarde et chargement automatiques.

---

## 📅 Livrables et échéances

| 📦 Livrable | ⏳ Échéance prévue |
|------------|-------------------|
| Cahier des charges complet | Semaine 1 |
| Prototype CLI fonctionnel | Semaine 3 |
| Prototype GUI (affichage et liens) | Semaine 4 |
| Version intégrée finale | Semaine 5 |
| Rapport technique et démo | Semaine 6 |

---
## 8. ✅ Critères de validation / d’acceptation

Le projet sera considéré comme validé lorsque les critères suivants seront remplis :

- Les interfaces **CLI et GUI** utilisent **la même base de données SQLite**, garantissant la cohérence et la persistance des données.
- Les fonctionnalités **CRUD** (création, consultation, modification et suppression) sont opérationnelles pour l’ensemble des entités :
  *Affaires, Suspects, Armes, Lieux et Villes*.
- Les **liaisons entre affaires et entités** (suspects, armes, lieux) fonctionnent correctement et sont stockées en base de données.
- Les **liens entre affaires** sont identifiés dynamiquement sur base d’éléments communs (suspects, armes ou lieux) et sont :
  - visibles sur le mur d’enquête graphique,
  - détaillés via une interaction utilisateur (clic sur le lien).
- Les **filtres** (par dates, armes, suspects, lieux, statut) permettent de restreindre correctement la liste des affaires affichées.
- Les **règles de validation métier** sont respectées :
  - dates valides et existantes,
  - unicité des codes postaux,
  - contrôle des champs obligatoires.
- Les performances sont suffisantes pour une utilisation fluide (temps de réponse immédiat pour les opérations courantes).
- L’interface graphique est **ergonomique, claire et intuitive**, reposant sur une représentation visuelle de type *mur d’enquête* (post-it et liens).
- Le code est :
  - structuré et modulaire,
  - commenté de manière pertinente,
  - conforme aux bonnes pratiques Python (programmation orientée objet, encapsulation, gestion des erreurs).
- Des **tests unitaires** couvrent les règles métier essentielles (création d’affaire, unicité des villes, liaisons).
- Un **pipeline d’intégration continue (GitHub Actions)** valide automatiquement l’initialisation de la base et l’exécution des tests unitaires.

**Exemples attendus :**
- Via la **CLI** :
  - création d’une affaire avec message de confirmation,
  - ajout d’un suspect, d’une arme ou d’un lieu à une affaire existante,
  - consultation des entités liées à une affaire via les menus.
- Via la **GUI** :
  - affichage des affaires sous forme de post-it,
  - affichage de liens entre affaires partageant des éléments communs,
  - affichage détaillé expliquant précisément la nature du lien (suspect, arme ou lieu commun).

---

## 9. 👥 Ressources et responsabilités

### Équipe projet (3 membres)

- 👨‍💻 **Développeur backend**  
  Conception du moteur de données, implémentation de la logique métier, gestion de la base de données SQLite et des liaisons entre entités.

- 🧑‍🎨 **Développeur interface graphique (GUI)**  
  Développement de l’interface graphique avec Tkinter, conception du mur d’enquête (post-it et liens), gestion des interactions utilisateur et des filtres visuels.

- 💻 **Développeur interface en ligne de commande (CLI)**  
  Développement de l’interface en ligne de commande, mise en place des menus interactifs, gestion des opérations CRUD via la CLI et interconnexion avec le moteur backend.

### 🧰 Outils et ressources

- **Langage** : Python  
- **Base de données** : SQLite  
- **Interface graphique** : Tkinter  
- **Contrôle de version** : Git / GitHub  
- **CI/CD** : GitHub Actions  
- **Environnement de développement** : IntelliJ IDEA / PyCharm / VS Code  

**Temps estimé de réalisation** : 6 semaines.


---

## 10. 📎 Annexes

- **Diagramme UML applicatif**  
  Représentation des classes principales du projet (GestionEnquetes, Affaire, Suspect, Arme, Lieu, Ville, Agent), de leurs attributs et des relations entre elles, incluant les interfaces **CLI** et **GUI** connectées au moteur métier commun.
<img width="607" height="1242" alt="dsfsdfdsf" src="https://github.com/user-attachments/assets/ba80dedd-e628-400a-ac2d-c6ad474c1df7" />

- **Diagramme UML de la base de données**  
  Modélisation des tables SQLite correspondant aux entités du projet, avec les clés primaires, clés étrangères et tables de liaison (AffaireSuspect, AffaireArme, AffaireLieu), assurant la cohérence entre la logique applicative et le stockage des données.
<img width="912" height="791" alt="dskfdg2" src="https://github.com/user-attachments/assets/f1b748e4-74ea-4821-9683-a1d8e17fd815" />




