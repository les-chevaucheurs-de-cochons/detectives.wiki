# Validation individuelle

---

## ROGER  
*ROGER Louis*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

**Travail réalisé :**  

| Question                                                  | Justification                                                                                                                   | Lien                                                                                                                                                                                                                                                                                                                                                                                                                                |
|-----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Quelles parties du cahier de charges avez-vous rédigées ? | J'ai travailler sur les points 7,8,9 et 10                                                                                      | [Point 7](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#-livrables-et-%C3%A9ch%C3%A9ances), [Point 8](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#8--crit%C3%A8res-de-validation--dacceptation),[Point 9](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#9--ressources-et-responsabilit%C3%A9s), [Point 10](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md#10--annexes) |
| Relues, complétées et corrigées ?                         | J'ai relu les points 1 à 6 affin de donner un feedback.                                                                         |                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Contenu et qualité suffisants.                            | Je pense que le contenu est de qualité, j'ai passé les points 7,8,9,10 dans Chat gpt affin de coriger les fautes d'orthographe. |                                                                                                                                                                                                                                                                                                                                                                                                                                     |

Le cahier des charges a été relu, complété et corrigé tout au long du projet afin de rester cohérent avec les fonctionnalités réellement implémentées.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML

| Question | Justification                                                                                                                                                            | Image |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------|
|A quelles parties du diagramme de classes avez-vous collaboré ?| J'ai  participé a l'iddée du fait qu'il y aurait une classe de gestion qui ferait une interface pour le gui, cli, l'uml s'est ensuite fait au fur et a mesure du projet. | <img width="800" height="1200" alt="dsfsdfdsf" src="https://github.com/user-attachments/assets/5f39b322-c51f-4b0b-b0c7-d30be0527f8f" />
|


---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

**Principes orientés objet :**
- définition de classes métier  
- instanciation des objets via des méthodes dédiées  
- utilisation cohérente des objets dans la logique métier


---

### 4. Séance 2 — `@property`

**Utilisation de `@property` :**
- encapsulation des attributs  
- accès contrôlé aux données (ex : positions visuelles dans le GUI)  
- amélioration de la lisibilité et de la sécurité du code


[Commit @property](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/3d3181fe18e8774f68e3485cf98477e4211efeb5)

---

### 5. Séance 2 — Containers

**Structures de données utilisées :**
- listes pour la gestion des collections (affaires, suspects, armes, lieux)  
- review du code de Diego pour dictionnaires, mappings et comparaisons 

[Commit dictionnaires, classes, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/3d3181fe18e8774f68e3485cf98477e4211efeb5)

[Commit dictionnaires, classes, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c3de204148d3578a591bd455056962d452cd6cdb)

[Commit dictionnaires, classes, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/b17b690624d39fac8fa69947b892cf0e121e4a2a)

[Commit dictionnaires, classes, ect](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/d579006cf0b5be0278e726f478f67e8e9b8dcde3)

---

### 6. Séance 2 — Exception

**Gestion des exceptions :**
- validation des entrées utilisateur (dates invalides, champs obligatoires)
- utilisation de `try / except` pour sécuriser les conversions de dates

[Utilisation de `try / except`](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)

---

### 7. Séance 2 — Avancé

**Fonctionnalités avancées utilisées :**

[- expressions régulières (validation de format de date)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)

[- fonctions lambda (affichage et filtres dynamiques)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)

[- compréhensions de listes et ensembles](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)

[- logique de filtrage avancée (dates, armes, suspects)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)

---
## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

- Test unitaire sur la création d'une affaire.
- Test unitaire sur l'unicité du code postal.
- Test unitaire sur la liaison d'un affaire a un suspect avec vérif direct en BDD.

[Commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/38104a5d0df89e779f990597f748759a02c26300)

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

**Apport pratique :**
Tout le monde à  bien participé en général Diego plus sur le backend, Romain sur le CLI et moi sur le GUI, mais chacun a pu reciew et ecrire un peu de code partout.

[- développement avancé de l’interface graphique (Tkinter)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/6d03123a34be251aa58659bf154970ec356bdc9a)
- mise en place du mur d’enquête interactif ([canvas](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/48361ba97334456e49c08fec5fcf93f40ef5ec17), [post-it](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/48361ba97334456e49c08fec5fcf93f40ef5ec17), [liens visuels](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c0f3bf5645bb3ae84f5a3c484a4a4ee554de6399))  
- ajout de filtres avancés [(dates, armes, suspects)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)

**Apport organisationnel :**
- travail structuré via branches Git  

<img width="1337" height="742" alt="Capture d&#39;écran 2025-12-17 204726" src="https://github.com/user-attachments/assets/8aff3ceb-64e0-4324-96cc-ee39bdf7ccee" />

- intégration et amélioration du code des autres membres  
- participation active aux pull requests

---

### 10. Séance 3 — Git

**Utilisation de Git :**
- commits fréquents et explicites  
- utilisation de branches dédiées (`gui`, `gui3`, `test-unitest`)  
- pull requests validées et mergées  
- historique clair montrant l’évolution du projet

**Éléments notables :**
- nombreuses pull requests validées  
- collaboration active à plusieurs  
- amélioration continue du projet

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
- Application exploitant une base de données  
- Architecture MV*  
- Système de logs  
- Workflow Git collaboratif  
- Automatisation CI avec GitHub Actions
- Création d'un exécutable


---

*Dernière mise à jour : 16/12/2025*
