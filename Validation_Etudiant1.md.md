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

#### À quelles parties du diagramme de classes avez-vous collaboré ?
J’ai participé à l’idée globale de l’architecture, notamment au fait qu’il y aurait  
une classe de gestion centrale servant d’interface entre le GUI, le CLI, j'ai aussi travailler sur une partie de la BDD.

Le diagramme UML s’est ensuite construit progressivement, au fur et à mesure de l’avancement du projet.

<img width="400" height="600" alt="Diagramme UML" src="https://github.com/user-attachments/assets/5f39b322-c51f-4b0b-b0c7-d30be0527f8f" />


#### Quelles classes avez-vous implémentées ?
J’ai implémenté la classe MainWindow, qui gère la fenêtre principale de l’interface graphique (GUI).
J'ai aussi participé a l'implémentation de la classe GestionEnquête(notament sur des fonctions CRUD en rapport avec les autres classes)[commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/4eca946664b9d1be7e73a5d0eea058e6007a360b).
Le reste du GUI a été en partie généré à l’aide d’outils d’IA générative, puis adapté si nécessaire.

#### Quelles classes du diagramme de classes avez-vous corrigées ?
J’ai corrigé les classes Lieu et Arme en supprimant des variables qui étaient initialement prévues pour le GUI  
mais qui ne sont plus utilisées, notamment les coordonnées x et y. [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/a4c6c5dbbd839e1f3600e83849da22fda8cf0bd8)



---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO

**Principes orientés objet :**

J'ai créer la classe MainWindow(qui hérite de tkinter afin d'avoir tous les éléments pour créer la fenêtre) qui sert de base pour le gui, qui prend dans son contructeur une instance de la GestionEnquetes.
[Lien du commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/7a62f1a9e5e60ce5aadc65a3017164395b70db62)
Elle est instancier dans la variable app [ligne 21](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/main_window.py#L21)

---

### 4. Séance 2 — `@property`

@property : utilisation des getters et setters.
J'utilise 2 getters et setters dans la classe MainWindow.

Les premiers getter/setter sert pour la définition du titre de le fenêtre [ligne 11](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L11) et [ligne 16](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L16). [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/7a62f1a9e5e60ce5aadc65a3017164395b70db62).
Les second servent pour icone de la fenêtre [ligne 25](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L25) et [ligne 28](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L28). [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/7a62f1a9e5e60ce5aadc65a3017164395b70db62).

---

### 5. Séance 2 — Containers

Ici menu_label([ligne 101](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L101), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/2dc584ee238e2fc7878bc40c0a3e4b7a2585f5d8)) sert a contenir la liste des labels pour un petits menu d'actions.
Ici resolutions([ligne 50](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L50), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/a7dc526c9a15a4ebd5bc633b57b90cae901cb765) sert a contenir une liste de résolutions qui servent à choisir la hauteur/largeur de la fenêtre.

---

### 6. Séance 2 — Exception
Ici, dans le setter de titre([ligne 18](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L18), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/7a62f1a9e5e60ce5aadc65a3017164395b70db62))je vérifie si la chaine de caractères est vide et si elle l'est, je capture l'érreur avec un raise.
Ici dans le setter de mon icon de fenêtre([ligne 35](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L35), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/7a62f1a9e5e60ce5aadc65a3017164395b70db62)), je fais un try exept pour ne pas avoir un crash si l'icon n'existe pas.

---

### 7. Séance 2 — Avancé

**Fonctionnalités avancées utilisées :**
Ici il y a une expressions régulières([ligne 30](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L30), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/639f434ace70a075ae6fc9ccd2a5884ce47f81e6)) pour vérifier le format du fichier demander(.ico).
Ici, il y a un décorateur @staticmethod ([ligne 90](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L90), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/a7dc526c9a15a4ebd5bc633b57b90cae901cb765)) affin de faire une fonction juste utile qui n'accède pas a l'objet.
Ici, il y a un map qui change ma chaine de caractères en 2 nombres([ligne 92](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/gui/main_window.py#L92), [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/a7dc526c9a15a4ebd5bc633b57b90cae901cb765)).

---
## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires

Fonction `creer_affaire` [Lien docstring/fonction](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/test/test.py#L25)

| # | Entrées (inputs) | Action testée | Résultat attendu |
|---|------------------|---------------|------------------|
| 1 | Titre = "Test Affaire"<br>Date = "01-01-2025"<br>Ville = "TestVille"<br>Code postal = "9999"<br>Statut = "en cours" | Création d’une affaire | Affaire créée avec un `id_affaire` non nul |
| 2 | Statut = "classée" | Modification de l’affaire | Le statut est mis à jour |
| 3 | id_affaire valide | Suppression de l’affaire | L’affaire n’est plus récupérable (`None`) |

---

Fonction `creer_ville` [Lien docstring/fonction](https://github.com/les-chevaucheurs-de-cochons/detectives/blob/main/test/test.py#L68)

| # | Entrées (inputs) | Action testée | Résultat attendu |
|---|------------------|---------------|------------------|
| 1 | Code postal = "1000"<br>Nom = "Bruxelles" | Création d’une ville | Ville créée et récupérable |
| 2 | Code postal = "1000"<br>Nom = "AutreVille" | Tentative de doublon | Exception levée |

[Commit1](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/38104a5d0df89e779f990597f748759a02c26300)
[Commit2](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/04e14d30eddfa716fa1192ae2fc7a84d2d44e43d)

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation

**Apport pratique :**
Tout le monde à  bien participé en général Diego plus sur le backend, Romain sur le CLI et moi sur le GUI et la classe Gestion enquête, mais chacun a pu reciew et ecrire un peu de code partout.

[- Développement avancé de l’interface graphique (Tkinter)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/6d03123a34be251aa58659bf154970ec356bdc9a) J'ai beaucoup été aider par l'ia générative mais surtout au niveau de la documentation.
- Mise en place du mur d’enquête interactif ([canvas](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/48361ba97334456e49c08fec5fcf93f40ef5ec17), [post-it](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/48361ba97334456e49c08fec5fcf93f40ef5ec17), [liens visuels](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/c0f3bf5645bb3ae84f5a3c484a4a4ee554de6399))  
- ajout de filtres avancés [(dates, armes, suspects)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/81f4506567fb0c785d22d003f356c369d45c49c5)
- J'ai aussi travailler en partie sur la [base de donnée(commit)](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/72404a25d04fb4f296ff97dd6e469ae552e34078) sqlite/uml
- Ajout des fonctions CRUD de la classe GestionEnquete [commit](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/4eca946664b9d1be7e73a5d0eea058e6007a360b)

**Apport organisationnel :**
- travail structuré via branches Git  

<img width="1337" height="742" alt="Capture d&#39;écran 2025-12-17 204726" src="https://github.com/user-attachments/assets/8aff3ceb-64e0-4324-96cc-ee39bdf7ccee" />

- intégration et amélioration du code des autres membres. Par exemples les classes [Lieu](url)et [Arme](url)
- participation active aux pull requests

---

### 10. Séance 3 — Git

**Utilisation de Git :**
- commits fréquents(un peu plus de 41) et explicites. J'ai éssayer d'en faire assez régulièrement mais parfois c'est compliquer. Exemple de commit: 
<img width="658" height="579" alt="image" src="https://github.com/user-attachments/assets/400487f4-0614-4b96-89fc-ab9e92c61e97" />
<img width="422" height="138" alt="image" src="https://github.com/user-attachments/assets/e00bd300-cdc2-426c-a5e8-4def73884435" />

- utilisation de branches dédiées (`gui`, `gui3`, `test-unitest`)(voir image point 9.)
- pull requests validées et mergées ver la branche main 

**Éléments notables :**
- nombreuses pull requests validées  
- collaboration active à plusieurs  
- amélioration continue du projet

---

## Bonus

**Éléments valorisants du projet :**
- application complète avec CLI et GUI synchronisés
- exploitation d’une base de données SQLite, la base de donnée permet de tout sauvegarder, elle est en local(Elle se crée pendant la première éxécution).
<img width="145" height="30" alt="image" src="https://github.com/user-attachments/assets/14e9293d-2790-4558-a898-1eda855c224f" />
- architecture de type *Model – View – Controller logique*  
- visualisation graphique des liens entre affaires  
<img width="571" height="254" alt="image" src="https://github.com/user-attachments/assets/f73225a4-46cb-461c-bb53-9aff40aee1ac" />

- filtres avancés
<img width="292" height="307" alt="image" src="https://github.com/user-attachments/assets/894e9485-fa94-4371-8bd1-af19ad2aaf9c" />

- workflow Git collaboratif(j'ai créer les cartes)
<img width="1433" height="668" alt="image" src="https://github.com/user-attachments/assets/79fd67e2-2948-4ce6-a350-dd8f13b96164" />

- pipeline [GitHub Actions](https://github.com/les-chevaucheurs-de-cochons/detectives/commit/a235f7dbb9c7fc07dec4a81c1aeadd2654fa5584) (CI)

- Application exploitant une base de données  
- Automatisation CI avec GitHub Actions
<img width="861" height="560" alt="image" src="https://github.com/user-attachments/assets/e1214d51-309c-4aa9-a078-2c364f57d280" />
- Création d'un exécutable pour le gui(à l'aide de pyinstaller)
<img width="1260" height="422" alt="image" src="https://github.com/user-attachments/assets/c7a08d8a-cdfe-48c8-975c-978e0b814dca" />



---

*Dernière mise à jour : 21/12/2025*
