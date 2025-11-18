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

## 8. ✅ Critères de validation / acceptation

- Les deux interfaces utilisent la même base de données.
- Chaque fonctionnalité CRUD fonctionne correctement.
- Les liens entre affaires sont correctement identifiés et affichés.
- Rapidité d’exécution.
- Interface graphique ergonomique et claire.
- Code commenté, structuré et conforme aux bonnes pratiques Python.
- Maquette de l'interface graphique principale ("post-it + liens").
![Exemple de maquette](images/exemple.png)
- Exemple de commande CLI :
  lien arme "Colt 45" Présente dans les affaires #123 et #145 (suspect commun : John Doe) "Vol au musée" -y Affaire #211 créée avec statut "en cours".

---

## 9. 👥 Ressources et responsabilités

### Équipe projet (3 membres)
- 👨‍💻 Développeur principal : conception du moteur de données et CLI.
- 🧑‍🎨 Développeur interface : création de la GUI et gestion des interactions visuelles.
- 🧪 Responsable technique : intégration, tests, documentation.

### 🧰 Outils et ressources
- Environnement de développement : IntelliJ IDEA, GitHub.
- Librairies Python : Tkinter.
- Temps estimé : 6 semaines.

---

## 10. 📎 Annexes

- Schéma conceptuel des entités (suspect, affaire, preuve, objet, lieu).

![Schéma du projet](images/schema1.png)
![Schéma du projet](images/schema2.png)
- Maquette de l’interface graphique principale (“post-it + liens”).

### 📝 Exemples de commandes CLI

