# Validation individuelle

---

## Nom de l’étudiant
Romain Roevros

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
*Quelles parties du cahier des charges avez-vous rédigées ?*  
*Les avez-vous relues, complétées et corrigées ?*  
*(Contenu et qualité suffisants.)*

Je me suis occupé de la [discussion avec le chatbot client](https://chatgpt.com/g/g-p-690c82e7de60819185f7d83a3dabd6f4). Grâce à ces échanges j'ai pu identifier les fonctionnalités à implanter au futur programme. Point 1, 2 et 3 du [cahier des charges](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md).

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
*À quelles parties du diagramme de classes avez-vous collaboré ?*  
*(Contenu et qualité suffisants.)*

J’ai participé à l’élaboration du premier diagramme de classes en début de projet, notamment pour définir les entités principales (Affaire, Suspect, Arme, Lieu) et leurs relations de base. En revanche, je ne me suis pas chargé de l’actualiser lorsque de nouvelles classes et fonctionnalités ont été ajoutées en fin de projet, cette mise à jour ayant été réalisée par d’autres membres de l’équipe.

Donc celui-ci:





Et non celui-ci:

<img width="202" height="414" alt="528241599-ba80dedd-e628-400a-ac2d-c6ad474c1df7" src="https://github.com/user-attachments/assets/f6921465-31cb-46ba-bb27-c0d7729fea90" />


De même pour le diagramme de la db, j'ai participé à l'élaboration de celui-ci:


<img width="307" height="208" alt="db" src="https://github.com/user-attachments/assets/a06b7978-58f9-4582-8f47-e6d2a007eb69" />



Et non celui-ci:


<img width="304" height="264" alt="db2" src="https://github.com/user-attachments/assets/6341e42b-ec01-4013-9fd6-611551be64c0" />




---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
*→ Ajouter le lien GitHub correspondant.*


Exemple de définition de classe : 

[Class CasierFormatError(Exception)](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/cli/affaires_cli.py#L9-L22)

**Le commit :** [feat(suspect): ajoute gestion du casier judiciaire](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/30b8b9875c53f09a7150f3397555c4c08fb6cbf5)


Exemple d'instance : 

[Création d'objet](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/test/test_suspect_casier.py#L9)

**Le commit :** [feat(suspect): ajoute gestion du casier judiciaire](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/30b8b9875c53f09a7150f3397555c4c08fb6cbf5)


Exemple d'utilisation : 

[Utilisation objets Suspect](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/cli/affaires_cli.py#L132-L140)

**Le commit :**[databse.py modifié (gestion des liens)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/99f58d66b06da4c1fee3d9ae195a4f9955fdda6f)


### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
→ Ajouter le lien GitHub correspondant.

Sur le modèle **Suspect**, j'ai ajouté la propriété **[a_casier avec getter + setter et son décorateur `@ensure_bool`](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ce28e808bbd9c8a2dd924fb23bc79514b8fd0909/backend/suspect.py#L36-L43)**, permettant d'accéder et modifier l'information de casier judiciaire de façon encapsulée, tout en appliquant des règles de validation métier via le champ **[ `casier` de la dataclass](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ce28e808bbd9c8a2dd924fb23bc79514b8fd0909/backend/suspect.py#L22)**.

**Le commit** : [feat(suspect): ajoute gestion du casier judiciaire](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/30b8b9875c53f09a7150f3397555c4c08fb6cbf5)


### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
*→ Ajouter le lien GitHub correspondant.*

Une utilisation de création de liste : 

Dans [affaires_cli.py](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/3e0e3ca6559ecfeaad1785e558d60548f0aa8bb3/cli/affaires_cli.py#L488-L493)

Une utilisation de dictionnaire : 

Dans [affaires_cli.py](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/3e0e3ca6559ecfeaad1785e558d60548f0aa8bb3/cli/affaires_cli.py#L697-L704)

Une utilisation de création d'ensemble set: 

Dans [affaires_cli.py](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/3e0e3ca6559ecfeaad1785e558d60548f0aa8bb3/cli/affaires_cli.py#L552-L557)

Une utilisation de tuple : 

Dans [affaires_cli.py](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/3e0e3ca6559ecfeaad1785e558d60548f0aa8bb3/cli/affaires_cli.py#L321-L323)


### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
*→ Ajouter le lien GitHub correspondant.*

J’ai créé une exception personnalisée [ValidationSuspectError](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/3e0e3ca6559ecfeaad1785e558d60548f0aa8bb3/backend/suspect.py#L6-L8), utilisée pour valider que l’attribut a_casier reçoit bien une valeur booléenne ( True  ou  False ).
Cette exception est levée dans le décorateur @ensure_bool dès qu’une valeur non booléenne est affectée au setter a_casier, ce qui empêche d’enregistrer un casier invalide sur un suspect.
Elle est ensuite attrapée dans un [petit bloc de code d’exemple](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/3e0e3ca6559ecfeaad1785e558d60548f0aa8bb3/backend/suspect.py#L116-L132) placé en fin de fichier, qui montre le comportement normal ( True / False ) et le cas d’erreur contrôlé lorsque l’on essaye de mettre  s.a_casier = "oui" .

**Le commit** : [feat: ValidationSuspectError complète (définir/lancer/attraper)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/fe17408eca4378f448a432cd1aaa334851524510)


### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
- *expressions régulières*  
- *filtres et maps*  
- *fonctions lambda*  
- *générateurs (hors property)*  
- *décorateurs*  
*→ Ajouter trois liens GitHub correspondant.*

**Expressions régulières**

Dans cli/affaires_cli.py, j'utilise re.match pour valider une date au format français dans [valider_date_fr](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/cli/affaires_cli.py#L29-L37)

**Décorateurs**

Dans backend/suspect.py, décorateur standard @property et son setter pour a_casier et décorateur personnalisé @ensure_bool. [lien](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/backend/suspect.py#L24-L77)

**Filtres**

Dans cli/affaires_cli.py, utilisation des compréhensions de liste et des sets pour filtrer et sélectionner des données. [lien1](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/cli/affaires_cli.py#L526-L530)[lien2](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ad8fef3dd553b9aac4f04c491f14181df1c90ad7/cli/affaires_cli.py#L552-L557)


---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

**Spécification 1 –  [demander_casier()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/b6d617a22d8ed51a76a29aab2768325ec81d2855/cli/affaires_cli.py#L9-L22)**

Si l’utilisateur saisit o, oui, y ou yes (insensible à la casse et aux espaces), la fonction demander_casier() renvoie True. Si l’utilisateur saisit n ,non ou no, elle renvoie  False. Pour toute autre valeur, une exception CasierFormatError est levée puis attrapée dans la fonction, un message d’erreur est affiché et la saisie est redemandée jusqu’à ce qu’une réponse valide soit fournie.

**Spécification 2 – Filtre par suspect dans [action_filtre()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/b6d617a22d8ed51a76a29aab2768325ec81d2855/cli/affaires_cli.py#L533-L557)**

Lorsque l’utilisateur choisit le filtre « Par suspect » dans action_filtre(), le programme affiche tous les suspects existants, demande un identifiant, puis ne conserve que les affaires pour lesquelles l’identifiant du suspect choisi apparaît dans l’ensemble des id_suspect liés à chaque affaire. Le résultat final est une liste d’affaires réduite aux seules affaires liées à ce suspect, ou un message « Aucun résultat » si aucune affaire ne correspond.


**Test unitaire 1 – pré‑condition sur [a_casier](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/b6d617a22d8ed51a76a29aab2768325ec81d2855/test/test_suspect_casier.py#L7-L11) **

Vérifie qu’affecter une valeur non booléenne ("oui") à la propriété a_casier déclenche bien une exception (ici ValueError) via le setter, ce qui garantit que le casier reste toujours de type booléen.


**Test unitaire 2 – post‑condition sur [a_casier](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/b6d617a22d8ed51a76a29aab2768325ec81d2855/test/test_suspect_casier.py#L13-L17) **

Vérifie que lorsqu’on affecte True à a_casier, la propriété renvoie bien True, ce qui confirme que la valeur est correctement enregistrée dans l’objet Suspect.

**Le commit** : [feat(suspect): ajoute gestion du casier judiciaire](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/30b8b9875c53f09a7150f3397555c4c08fb6cbf5)

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*  
- *dans l’organisation*

**En pratique**

Mon apport principal porte sur l’interface en ligne de commande pour la gestion des affaires ( affaire_cli.py ). J’ai implémenté la boucle principale du menu, les actions de création, modification, suppression et filtrage des affaires, ainsi que la gestion interactive des liens avec les suspects, les armes et les lieux (inclus modification de database.py). J'ai aussi fait de la correction de bugs ou de potentielles failles sur le GUI. 

**Dans l'organisation**

J'ai fais plusieurs commits, les premiers n'étant pas très clairs car très conséquents. Je testais souvent le cli et le gui pour être sûr que ceux si ne contenaient pas de failles et correspondaient bien à ce que nous voulions. Je communiquais avec le groupe sur les changements que je complais appliquer prochainement.


### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  
- *nombre de commits*  
- *utilisation de branches*  
- *autres éléments pertinents*

**Format et nombre de commits :**

J'ai fait 8 commits (en dehors des commits de merge), chacun assez lourds car n'ayant pas pensé directement à la clarté des modifications apportées au code. les titres de ceux si sont relativement clairs dans le cadre d'un projet comme celui-ci.


**Utilisation de branches** 

Au début du projet j'ai créé une branche perso " CRUD-CLI " que j'ai gardé tout au long du projet et utilisé pour mes modifications dans le code. Une fois commit et push, je faisais un merge vers le main du repo.

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

**Architecture type MVW (backend + CLI + GUI)**

Le projet a :

un backend (modification de suspect.py et ajout des liaisons claires avec la db
un CLI ( cli/affaires_cli.py, beaucoup codé personnellement)
un GUI (aidé à tester et corriger)

**Concepts avancés bien utilisés**

décorateurs : @ensure_bool pour a_casier + usage de @property.
expressions régulières : valider_date_fr avec re.match dans affaires_cli.py. 
exceptions personnalisées : ValidationSuspectError et CasierFormatError.

---

*Dernière mise à jour : [date]*