# Architecture 
 ## Schéma d'architecture  
![Untitled Diagram](https://user-images.githubusercontent.com/71312500/159279020-f1583ae9-ef97-4d15-9450-446aecfce175.jpg)  
L'utilisateur interagit avec le PC  
Le PC communique le serveur web ou l'API sur Internet  
Si Serveur Web :  
Le serveur Web renvoie une réponse à l'ordinateur de l'utilisateur  
Si API :  
L'API communique avec la Database  
La Database renvoie une réponse à l'API  
L'API renvoie la réponse à l'ordinateur de l'utilisateur par Internet.

## Organisation du code  
![File Structure](https://user-images.githubusercontent.com/71312500/158370685-bd5338b8-0dd8-42d2-9a88-fb43188160f1.jpg)

# Backend

## Node JS  
Node.js est un environnement bas niveau permettant l’exécution de JavaScript côté serveur.

### Justification du choix 

| Critères |  NodeJS |  PHP | Python |
|---|---|---|---|
| Vitesse  |  Node plus rapide que PHP |  Plus lent que Node bien que rapide | Python rapide mais lourd à exécuter  ||   
| Base de données | interaction avec tous types de bases de données  |  interaction avec tous systèmes de bases de données conventionnelles | Langage pas optimisé pour  ||  
| Synchronicité  | asynchrone | asynchrone | Langage synchrone, peut-être asynchrone mais mise en place difficile  | | |

**Conclusion**  
Comme nous pouvons le voir ci-dessus, Node a bien des avantages qui nous intéressent dans notre projet. De plus, vu que la base de données utilisée en développement et celle qui sera utilisée en production ne seront pas les mêmes, le fait que Node n'ait pas problème de compatibilité avec toutes les types de bases de données est un atout et nous aidera par la suite.

Pour finir, nous avons décidé d'utiliser le modèle **MERN** stack : (**M**)ongoDB (**E**)xpress (**R**)eact (**N**)odeJS comme cela tout le frontend et le backend seront en Javascript pour une meilleure optimisation du code.

### Diagramme de classes UML

![UML](https://user-images.githubusercontent.com/93135833/158214793-4bc7314c-c734-47cd-b551-aa946e7183b9.png)  
Les systèmes NoSQL (à quelques exceptions près) ne proposent pas de schéma, ou en tout cas rien d’équivalent aux schémas relationnels, il n'y a donc pas de liens entre les classes.

### Fonctionnement

Le frontend va faire une requête à l'API pour avoir, par exemple, des liens vers les images des livres et l'API va demander à la base de données qui va lui renvoyer les liens vers les images. L'API ensuite renvoie cela au site web qui va les afficher.

# API  
[Lien vers la liste des endpoints documentés](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Documentation-de-l'API)

## Principes de nommage  
kebab-case : pour les URLs  
CamelCase : pour les paramêtres en query String et les ressources

### Exemple :
Récupérer les BDs de la base de données:  
![image](https://user-images.githubusercontent.com/71312500/158613940-8ef74596-7b72-492e-ba83-152df15f12ef.png)  
 
## Technologies utilisées  
Express : Framework standard basé sur NodeJS, utilisé pour la gestion des endpoints  
Mongoose : Bibliothèque de programmation javascript orientée objet, utilisée dans la liaison avec la base de données MongoDB  
  
## Outils  
Virtual Studio Code: Editeur de texte  
PostMan API : Outils de test d'API  
 

# Base de données : Mongo DB
1. Justification du choix  
**MERN** stack : (**M**)ongoDB (**E**)xpress (**R**)eact (**N**)odeJS  
Nous justifions donc le choix de MongoDB par l'utilisation d'un MERN stack .

## Diagrammes
MongoDB a été conçue dans une optique de développement, avec l'objectif de se libérer de la base de données et d'augmenter la productivité. Avec MongoDB, il suffit de stocker les données telles qu'elles sont utilisées dans l'application et de les interroger au moyen d'un langage de requête moderne. Le schéma est flexible, ce qui permet aux développeurs d'intégrer continuellement de nouvelles fonctionnalités.
  

# Frontend 

**React**

1. Justification du choix du Framework JS  
**React** : Framework javascript utilisé dans la conception d'un **MERN** : (**M**)ongoDB (**E**)xpress (**R**)eact (**N**)odeJS. 
React est une bibliothèque JavaScript open source dédiée à la création d'interfaces utilisateurs. Elle a tellement évolué qu'on la qualifie désormais de framework. React est réputé pour accélérer les vitesses de chargement des sites et ce , grâce à un DOM Virtuel, qui met à jour le rendu dans le navigateur seulement en cas de nécessité. Les performances s'en retrouvent accélérées et optimisées.

| Critères |  React |  Angular | Vue.JS |
|---|---|---|---|
| Intégration| Redux  | rxJS | / ||   
| Structure | Modulaire  |  Structure stricte imposée | Structure simplifiée  ||  
| Langage | Javascript | Typescript | Javascript   | | |

2. Justification du choix pour la mise en oeuvre du CSS  
**React-Bootstrap** : Re-Implémentation complète de Bootstrap en utilisant des composants React sans aucune dépendance à Bootstrap ou jQuery.   
Nous avons choisi ce Framework car il inclut une compatibilité mobile très complète et détaillée, tout en laissant libre cours aux développeurs de modifier à sa guise les composants.

3. Apparence

****Maquette #1****
![Maquette#1](https://user-images.githubusercontent.com/93135833/156764917-a0b94e45-4bba-4ba8-99ba-bde814851392.png)

****Maquette #2****
![Maquette#2](https://user-images.githubusercontent.com/71312500/159046579-12e2d2ce-546d-4652-bebc-cf151dc2658d.png)


****Maquette #3****
![Maquette#3](https://user-images.githubusercontent.com/71312500/158590666-78ede4bc-0de7-4f45-b067-678bc2d1e6d1.png)

****Maquette #4****
![image](https://user-images.githubusercontent.com/71312500/158657808-3d7c70a3-1fc4-4bb3-b6e8-093f3c1fdd3e.png)  

****Maquette #5****
![screenshot-localhost_3000-2022 03 20-17_17_56](https://user-images.githubusercontent.com/93135833/159172025-f3cddda9-eff1-4333-aecb-6f77f9264dcf.png)


4.  Fonctionnement  

Lorsque un utilisateur clique sur le bouton BD (du menu du bédéthèque), l'utilisateur est redirigé vers la route **/bedetheque** par le Frontend.  
Une requête va alors être générée par le Backend qui va questionner la base de données MongoDB.  
La réponse étant renvoyée vers le Frontend, ce dernier va la traiter et créer autant de cartes que de bd reçues et va pour finir, les afficher à l'utilisateur.