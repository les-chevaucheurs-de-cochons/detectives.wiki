# Validation individuelle

---

## ROEVROS
*ROEVROS Romain*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges
Je me suis chargé de discuter avec le bot pour pouvoir bien identifier les besoins du client pour la réalisation du [cahier des charges](https://github.com/les-chevaucheurs-de-cochons/detectives/wiki/Cahier_des_charges.md) (voir [discussion avec le bot](https://chatgpt.com/g/g-p-690c82e7de60819185f7d83a3dabd6f4)).

Réalisation du .docx du cahier des charges.

---

## Concevoir et modéliser une solution sur base d’un cahier des charges

### 2. Séance 1 — Diagramme UML
Réalisation du diagramme de la db et les liens entre les différentes tables.

<img width="304" height="264" alt="image" src="https://github.com/user-attachments/assets/3fb673e3-d436-4290-a753-d506d9364136" />


---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
[gestion_enquete.py](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py) est l’exemple le plus parlant. La classe [GestionEnquetes](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L14) définit, instancie et utilise :

[creer_affaire()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L20) dans [action_ajouter()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L589)

[creer_suspect()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L51) dans [choisir_ou_creer_suspects()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L75)

[creer_arme()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L85) dans [choisir_ou_creer_armes()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L144)

[creer_lieu()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L134) dans [choisir_ou_creer_lieux()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L216)


### 4. Séance 2 — @property
Utilisation des getters dans tous les modèles + CLI :

[Affaire.uid](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/affaire.py#L41) dans [lister_affaires_court()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L62)

[Suspect.uid](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/suspect.py#L24)dans [action_lister()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L354)

[Arme.uid](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/arme.py#L23) dans [choisir_ou_creer_armes()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/cli/affaires_cli.py#L144)

### 5. Séance 2 — Containers

affaires_cli.py  utilise :

Listes : [Filtrage statut](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/dbc20a429d09656ece4cab5cf14acf6d80cfffbe/cli/affaires_cli.py#L459)

Ensembles : [IDs suspects](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/dbc20a429d09656ece4cab5cf14acf6d80cfffbe/cli/affaires_cli.py#L531)
 


gestion_enquete.py utilise :

Dictionnaires : [Ville lookup](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L123)

### 6. Séance 2 — Exception
*Définir votre propre exception, l’utiliser à bon escient, la lancer et l’attraper.*  
*→ Ajouter le lien GitHub correspondant.*

### 7. Séance 2 — Avancé

Regex : [valider_date_fr()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/dbc20a429d09656ece4cab5cf14acf6d80cfffbe/cli/affaires_cli.py#L13)

Filtres : [action_filtre()](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/dbc20a429d09656ece4cab5cf14acf6d80cfffbe/cli/affaires_cli.py#L436)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

Nous avons su correctement répartir la charge de travail. J'ai la sensation que chacun y a donné du sien et à niveau égal. Personnellement je me suis d'abord beaucoup penché sur le CLI et ensuite sur la résolution de certains bugs persistants dans le CLI ou le GUI.

La plupart du temps nous discutions rapidement des modifications apportées, ou alors on travaillait directement en appel + partage d'écran.

### 10. Séance 3 — Git
Branches personnelles, commits, pull requests avec review, merges sur main, et GitHub Project pour gestion visuelle des tâches.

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

Application exploitant une base de données

SQLite avec liaisons many-to-many : 

[AffaireSuspect](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L197)

[AffaireArme](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L208)

[AffaireLieu](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/2136087715195912fa41357c68b78ff29f7762e4/backend/gestion_enquete.py#L219)

---

*Dernière mise à jour : [18/12/25]*