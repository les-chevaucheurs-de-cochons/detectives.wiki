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

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
*→ Ajouter le lien GitHub correspondant.*

### 4. Séance 2 — @property
*@property : utilisation des getters et setters.*  
→ Ajouter le lien GitHub correspondant.

Sur le modèle **Suspect**, j'ai ajouté la propriété **[a_casier avec getter + setter et son décorateur `@ensure_bool`](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ce28e808bbd9c8a2dd924fb23bc79514b8fd0909/backend/suspect.py#L36-L43)**, permettant d'accéder et modifier l'information de casier judiciaire de façon encapsulée, tout en appliquant des règles de validation métier via le champ **[ `casier` de la dataclass](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/ce28e808bbd9c8a2dd924fb23bc79514b8fd0909/backend/suspect.py#L22)**.

**Le commit** : [feat(suspect): ajoute gestion du casier judiciaire](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/30b8b9875c53f09a7150f3397555c4c08fb6cbf5)


### 5. Séance 2 — Containers
*Structures de données en Python (listes, dictionnaires, ensembles, tuples…).*  
*→ Ajouter le lien GitHub correspondant.*

Dans mon interface CLI ( main_cli.py ), j’utilise plusieurs structures de données natives de Python pour manipuler les entités du projet. Par exemple, dans  action_filtre , je construis dynamiquement une liste d’affaires filtrées en fonction de différents critères (date, statut, texte, suspect ou arme) en parcourant la liste retournée par  gestion.get_affaires()  et en ajoutant les affaires correspondantes dans une nouvelle liste  résultats.

J’utilise également des ensembles (set) pour extraire et comparer efficacement les identifiants liés. Par exemple, pour filtrer les affaires par suspect ou par arme (choix == "5" et choix == "6"), je construis un set des identifiants de suspects ({s.id_suspect for s in a.get_suspects()} ) ou d’armes ( {ar.id_arme for ar in a.get_armes()} ) pour chaque affaire, puis je teste l’appartenance de l’ID choisi dans ces ensembles. De même dans action_liens, j’utilise des ensembles d’IDs (ids_lieux_ref, ids_suspects_ref, ids_armes_ref) et des opérations d’intersection (&) pour trouver rapidement les lieux, suspects et armes communs entre deux affaires. 

Ces usages montrent que j’emploie personnellement des listes et des ensembles pour filtrer, croiser et rechercher des informations métier dans le CLI, en exploitant les capacités des containers Python pour gérer des collections d’objets de manière expressive et efficace. 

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

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

### Spécification 1 –  demander_casier() 

Si l’utilisateur saisit o, oui, y ou yes (insensible à la casse et aux espaces), la fonction demander_casier() renvoie True. Si l’utilisateur saisit n ,non ou no, elle renvoie  False. Pour toute autre valeur, une exception CasierFormatError est levée puis attrapée dans la fonction, un message d’erreur est affiché et la saisie est redemandée jusqu’à ce qu’une réponse valide soit fournie.

### Spécification 2 – Filtre par suspect dans action_filtre()

Lorsque l’utilisateur choisit le filtre « Par suspect » dans action_filtre(), le programme affiche tous les suspects existants, demande un identifiant, puis ne conserve que les affaires pour lesquelles l’identifiant du suspect choisi apparaît dans l’ensemble des id_suspect liés à chaque affaire. Le résultat final est une liste d’affaires réduite aux seules affaires liées à ce suspect, ou un message « Aucun résultat » si aucune affaire ne correspond.


---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *en pratique*  
- *dans l’organisation*

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  
- *nombre de commits*  
- *utilisation de branches*  
- *autres éléments pertinents*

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

---

*Dernière mise à jour : [date]*