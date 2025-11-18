# 🕵️‍♂️ EPIC & User Stories – Logiciel de gestion des enquêtes criminelles

---

# 📚 Table des matières
- [🟣 EPIC 1 — Centralisation des affaires](#-epic-1--centralisation-des-affaires)
- [🟣 EPIC 2 — Gestion simple des affaires](#-epic-2--gestion-simple-des-affaires)
- [🟣 EPIC 3 — Gestion des personnes interrogées](#-epic-3--gestion-des-personnes-interrogées)
- [🟣 EPIC 4 — Gestion des preuves](#-epic-4--gestion-des-preuves)
- [🟣 EPIC 5 — Visualisation des liens (GUI)](#-epic-5--visualisation-des-liens-gui)
- [🟣 EPIC 6 — Analyse textuelle rapide (CLI)](#-epic-6--analyse-textuelle-rapide-cli)
- [🟣 EPIC 7 — Suivi de l'avancement](#-epic-7--suivi-de-lavancement)
- [🟣 EPIC 8 — Simplicité & ergonomie](#-epic-8--simplicité--ergonomie)
- [🟣 EPIC 9 — Moteur central partagé](#-epic-9--moteur-central-partagé)
- [🟣 EPIC 10 — Recherche & corrélation](#-epic-10--recherche--corrélation)
- [🟣 EPIC 11 — Sécurité & fiabilité](#-epic-11--sécurité--fiabilité)
- [🟣 EPIC 12 — Confort de travail](#-epic-12--confort-de-travail)

---

# 🟣 EPIC 1 — Centralisation des affaires
### 🎯 Besoin exprimé
L’enquêteur perd ses notes, mélange les informations et n’arrive plus à retrouver ce qu’il cherche.

### 🟩 User Stories
- **US1.1** — En tant qu’enquêteur débordé, je veux centraliser toutes mes affaires dans un seul logiciel pour éviter les carnets dispersés.
- **US1.2** — En tant qu’enquêteur, je veux voir le numéro, la date, le lieu et le statut d’une affaire d’un seul coup d’œil.
- **US1.3** — En tant qu’enquêteur, je veux pouvoir rechercher une affaire rapidement sans fouiller dans les dossiers.

---

# 🟣 EPIC 2 — Gestion simple des affaires
### 🎯 Besoin exprimé
L’enquêteur mélange les infos et a besoin de corriger facilement ses dossiers.

### 🟩 User Stories
- **US2.1** — Créer une nouvelle affaire simplement.
- **US2.2** — Modifier une affaire pour corriger ou compléter des informations.
- **US2.3** — Supprimer une affaire en cas d’erreur.
- **US2.4** — Changer le statut d’une affaire (en cours / classée / suspendue).

---

# 🟣 EPIC 3 — Gestion des personnes interrogées
### 🎯 Besoin exprimé
Il mélange les suspects, leurs relations, leurs déclarations.

### 🟩 User Stories
- **US3.1** — Enregistrer une personne interrogée (identité + témoignage).
- **US3.2** — Associer un suspect à une affaire.
- **US3.3** — Visualiser les relations entre suspects.

---

# 🟣 EPIC 4 — Gestion des preuves
### 🎯 Besoin exprimé
Il reçoit des objets ou analyses sans savoir d’où ils viennent.

### 🟩 User Stories
- **US4.1** — Ajouter des preuves (objets, analyses…).
- **US4.2** — Savoir précisément l’origine de chaque preuve.
- **US4.3** — Associer une preuve à une affaire.

---

# 🟣 EPIC 5 — Visualisation des liens (GUI)
### 🎯 Besoin exprimé
Voir visuellement les connexions entre affaires.

### 🟩 User Stories
- **US5.1** — Afficher chaque affaire sous forme de post-it clair et lisible.
- **US5.2** — Relier automatiquement les affaires ayant un suspect, lieu ou arme en commun.
- **US5.3** — Cliquer sur une affaire pour afficher tous ses liens.
- **US5.4** — Naviguer avec zoom, déplacement et filtres.
- **US5.5** — Mettre en évidence les liens critiques (suspect récurrent, arme identique…).

---

# 🟣 EPIC 6 — Analyse textuelle rapide (CLI)
### 🎯 Besoin exprimé
Obtenir des explications textuelles précises via des commandes.

### 🟩 User Stories
- **US6.1** — Rechercher une arme, un suspect ou un lieu via une commande.
- **US6.2** — Afficher les affaires liées sous forme de texte explicatif :
  > “Affaire X est liée à Y car elles partagent : suspect A + lieu B + arme C.”
- **US6.3** — Ajouter / modifier / consulter les éléments en CLI.
- **US6.4** — Générer des rapports textuels (corrélations, suspects récurrents…).

---

# 🟣 EPIC 7 — Suivi de l'avancement
### 🎯 Besoin exprimé
Il ne veut plus que “les dossiers s’empilent sans savoir qui fait quoi”.

### 🟩 User Stories
- **US7.1** — Voir l’avancement de chaque affaire.
- **US7.2** — Assigner une affaire à un collègue (optionnel).
- **US7.3** — Trier les affaires par priorité.

---

# 🟣 EPIC 8 — Simplicité & ergonomie
### 🎯 Besoin exprimé
Il veut “quelque chose de simple, pas d’un engin compliqué”.

### 🟩 User Stories
- **US8.1** — Avoir une interface simple et non surchargée.
- **US8.2** — Afficher des post-its lisibles et minimalistes.
- **US8.3** — Se rapprocher du confort d’un dossier papier, mais sans le chaos.

---

# 🟣 EPIC 9 — Moteur central partagé
### 🎯 Besoin exprimé
GUI et CLI doivent fonctionner sur les mêmes données.

### 🟩 User Stories
- **US9.1** — Avoir un moteur central unique partagé par les deux interfaces.
- **US9.2** — Gérer les relations entre entités dans ce moteur.
- **US9.3** — Synchroniser CLI et GUI sur la même base de données.

---

# 🟣 EPIC 10 — Recherche & corrélation
### 🎯 Besoin exprimé
Comprendre facilement “qui est lié à quoi”.

### 🟩 User Stories
- **US10.1** — Rechercher un suspect, une arme ou un lieu et voir les affaires correspondantes.
- **US10.2** — Voir pourquoi deux affaires sont liées.
- **US10.3** — Identifier automatiquement les relations significatives.

---

# 🟣 EPIC 11 — Sécurité & fiabilité
### 🎯 Besoin exprimé
Ne jamais perdre de données d’enquête.

### 🟩 User Stories
- **US11.1** — Sauvegarde automatique des modifications.
- **US11.2** — Chargement automatique des données au démarrage.

---

# 🟣 EPIC 12 — Confort de travail
### 🎯 Besoin exprimé
Un outil qui facilite vraiment la vie.

### 🟩 User Stories
- **US12.1** — Gagner du temps au quotidien.
- **US12.2** — Avoir une vue d’ensemble claire des affaires.
- **US12.3** — Réduire les erreurs humaines dans la gestion des données.

