# Validation individuelle

---

## Nom de l’étudiant
*DUCAMP Diego*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

**Travail réalisé :**  
J’ai participé à la rédaction du cahier des charges fonctionnel du projet . Sur les points 4,5 et 6. **.

[Point 4](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#4--fonctionnalités-attendues)

<img width="1084" height="578" alt="image" src="https://github.com/user-attachments/assets/35aaa679-e677-4d87-84e7-43a64d3e3cc1" />

[Point 5](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#5-%EF%B8%8F-contraintes-techniques-et-autres)

<img width="878" height="287" alt="image" src="https://github.com/user-attachments/assets/4ff4ab7e-d0bc-4e29-992f-2fb400c5011e" />

[Point 6](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#6-%EF%B8%8F-données-stockage-et-intégration)

<img width="584" height="341" alt="image" src="https://github.com/user-attachments/assets/8e74718b-01a6-4f76-8ba2-3ca035df8bda" />


Le cahier des charges a été relu, complété et corrigé tout au long du projet afin de rester cohérent avec les fonctionnalités réellement implémentées.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

**Apport personnel :**  
J’ai surtout aidé a la conception du Diagramme par l'apport d'idée logiques qui devaient se trouver sur celui ci :
- aide a la modélisation des classes principales (`Affaire`, `Suspect`, `Arme`, `Lieu`)  
- mise en place des relations entre futures classes et possibles caracteristiques de celles-ci

<img width="134" height="181" alt="suspect" src="https://github.com/user-attachments/assets/c1a3248a-dac1-4cc8-af53-8bd8247c314c" />

<img width="134" height="195" alt="affaire" src="https://github.com/user-attachments/assets/3a396cf5-16d4-464d-8074-7d1a601f8cfa" />

<img width="149" height="144" alt="arme" src="https://github.com/user-attachments/assets/8a92b9e4-9984-4060-bbff-dc7e1060e8d9" />

<img width="110" height="148" alt="lieu" src="https://github.com/user-attachments/assets/341ac61a-b70f-466f-9389-100d8c199475" />



Le diagramme UML a été mis à jour régulièrement pour refléter l’architecture finale du projet.

### 3. Séance 1 — Base OO

**Principes orientés objet :**
- Creation des classes dans le backend
- instanciation des objets via des méthodes dédiées  
- utilisation cohérente des objets dans la logique métier

<img width="197" height="238" alt="image" src="https://github.com/user-attachments/assets/063b9095-b5ed-45cb-918a-b16519719f21" />


[Commit Classe Preuve](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/6f9de058fdd06b49b62d9110cb6c3f18a4727cb3)

[Commit Classe Affaire](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/d579006cf0b5be0278e726f478f67e8e9b8dcde3)

[Commit Classe Suspect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/b17b690624d39fac8fa69947b892cf0e121e4a2a)

[Commit Classe Arme](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/f608d8f0933540b04726ff8e2e9b39ea1302582f)

[Commit Classe Lieu](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c3de204148d3578a591bd455056962d452cd6cdb)


### 4. Séance 2 — @property

**Utilisation de `@property` :**
- J’ai encapsulé l’attribut statut via un @property avec setter afin de garantir une validation douce tout en conservant la compatibilité avec le code existant.

<img width="625" height="337" alt="image" src="https://github.com/user-attachments/assets/c6d4c791-1ed4-4e63-ba2b-74415c23d31c" />


[Commit @Property Dans Classe affaire (ligne 24)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/123ca85ce13a77ac201472b32e1e1b70d993500e)

### 5. Séance 2 — Containers

**Structures de données utilisées :**
- listes pour la gestion des collections (affaires, suspects, armes, lieux)  
- retourner des collections d’objets métiers
- structurer les relations entre entités

[Commit dictionnaires, Lieu, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c3de204148d3578a591bd455056962d452cd6cdb)

[Commit dictionnaires, Suspect, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/b17b690624d39fac8fa69947b892cf0e121e4a2a)

[Commit dictionnaires, Affaire, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/d579006cf0b5be0278e726f478f67e8e9b8dcde3)

### 6. Séance 2 — Exception

**Gestion des exceptions :**
- Condition Pre qui nous permet de verifier si la date respecte bien le format necssaire 
- Condition Post qui verifie si il y a bien un ID qui est ajouté a la nouvelle affaire  

<img width="614" height="129" alt="image" src="https://github.com/user-attachments/assets/3f0a74fb-f925-475f-8da8-15f1d6e251a5" />

<img width="770" height="135" alt="image" src="https://github.com/user-attachments/assets/b7c66964-b1a2-497d-ac57-c1f2c7ecf5a8" />


[Commit class Affaire / PRE et POST (ligne 96 , ligne 115)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/acf834b22aaf4fd4a574118c3d5429adde2cea0c)



### 7. Séance 2 — Avancé
*Utilisation des fonctionnalités :*  
- fonctions lambda : Slicing sur tuple dans lieu.py
- générateurs : range dans l'Auth
- décorateurs : @classmethod dans lieu.py

[Commit @classmethod, Lieu (ligne 41)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c3de204148d3578a591bd455056962d452cd6cdb)

[Commit in range, Auth (ligne 92)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/61a2dd034d6b4844d0a42e962107e305c10480dc)

[Commit Slicing Tuple, Lieu (ligne 137)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c3de204148d3578a591bd455056962d452cd6cdb)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

- Détecter rapidement les régressions lors des modifications du code.
- Vérifier les comportements attendus sur les cas normaux et sur les cas d’erreur.
- Tester la logique métier de manière isolée, sans dépendre de la base de données ni de l’interface graphique.
- Nous avons utilisé le module unittest de python

[Commit test Unitaires](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/018205236ee3bce86d9d362a1e245a694b2da5d0)

<img width="901" height="131" alt="image" src="https://github.com/user-attachments/assets/d6c6d22b-fb3f-47fa-a57c-91a78c03180e" />



---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

**Apport pratique :**
- Toute la realisation du Backend + aide a la conception du Gui ainsi que plusieurs test Cli, Integration de l'Authentification dans le Gui ainsi que le Cli.

[Commit Backend](https://github.com/les-chevaucheurs-de-cochons/detectives/tree/main/backend)

**Apport organisationnel :**
- Tout le monde à  bien participé en général Louis plus sur le Gui, Romain sur le CLI et moi sur le Backend, mais chacun a pu review et ecrire un peu de code partout.
- Plusieurs reunions en bibliotheque en groupe et des appels planifiés casi toutes les semaines, on avait pas besoin de demander a quelqu'un de travailler, tout le monde savait quoi faire grace a nos appels hebdomadaires .
- intégration et amélioration + review des code des autres membres  

### 10. Séance 3 — Git

**Utilisation de Git :**

- Utilisation de l'onglet Projet pour montrer au groupe ou en est chaque partie du projet 

<img width="1800" height="400" alt="image" src="https://github.com/user-attachments/assets/577c4a85-2313-4ddf-865a-6fbcef801e21" />

- Utilisation de branch personelle pour commit avant de merge dans le main 

<img width="1550" height="300" alt="image" src="https://github.com/user-attachments/assets/6872394e-fab3-4f1e-b2ef-6c39c7f5531d" />

- Plusieurs Merge Requests

<img width="742" height="261" alt="image" src="https://github.com/user-attachments/assets/b6f7ec87-759e-4cb5-9054-05a327216455" />


---

## Bonus

**Éléments valorisants du projet :**
- application complète avec CLI et GUI synchronisés  
- exploitation d’une base de données SQLite  
- architecture de type *Model – View – Controller logique*  
- système de logs  
- visualisation graphique des liens entre affaires  
- filtres avancés  
- workflow Git collaboratif  
- pipeline [GitHub Actions](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/a235f7dbb9c7fc07dec4a81c1aeadd2654fa5584) (CI)

**Exemples bonus remplis :**
- Authentification Login

<img width="294" height="229" alt="image" src="https://github.com/user-attachments/assets/d80e9847-a467-402f-ab78-6cacb775c548" />

[Creation Authentificateur](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/61a2dd034d6b4844d0a42e962107e305c10480dc)

- Système de logs (Utilisation de librairie Logging)

[Creation Logger](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/b9568c9eb2a13f463d930a4411b0f39a39f926fa)

---

*Dernière mise à jour : 21/12/2025*