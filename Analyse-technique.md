# Architecture 
 ## Schéma d'architecture  
![Diagram](https://user-images.githubusercontent.com/71312500/158193564-9113422e-afbf-4397-ae99-8cf9c54563ba.png)

# Backend

## Node JS

### Justification du choix 

| Critères |  NodeJS |  PHP | Python |
|---|---|---|---|
| Vitesse  |  Node plus rapide que PHP |  Plus lent que Node bien que rapide | Python rapide mais plus lourd à exécuter dans certains cas de figures mais plus lent dans l'ensemble que Node   ||   
| base de données | Peut interagir avec tous les types de base de données  |  peut interagir avec tous les systèmes de base de données conventionnelles, légèrement plus limité que Node |  Python a accès à plusieurs base de données mais pas toutes et le langage n'est pas optimisé pour  ||  
| synchronicité  | asynchrone | asynchrone | Python est un langage synchrone mais peut-être rendu asynchrone: le problème est que la mise en place est difficile et inutile dans le cadre de notre projet tenant compte du fait que nous avons accès à Node.  | | |

**Conclusion**  
Comme nous pouvons le voir ci-dessus, Node a bien des avantages qui nous intéresse dans notre projet. De plus, vu que la base de données utilisée en développement et celle qui sera utilisée en production ne seront pas les mêmes, le fait que Node n'a pas problème de compatibilité avec toutes les types de base de données nous intéresse et nous aidera par la suite.
### Organisation du code  
![File Structure](https://user-images.githubusercontent.com/71312500/158370685-bd5338b8-0dd8-42d2-9a88-fb43188160f1.jpg)


### Diagramme de classes UML

![UML](https://user-images.githubusercontent.com/93135833/158214793-4bc7314c-c734-47cd-b551-aa946e7183b9.png)  
Nos classes ne sont pas reliées entre elles car ce sont des classes n'ayant aucun lien entre elles.

### Fonctionnement

Le frontend va faire une requête à l'API pour avoir, par exemple, des liens vers les images des livres et l'API va demander à la base de données qui va lui renvoyer les liens vers les images. L'API ensuite renvoie cela au site web qui va les afficher.

# API  
[Lien vers la liste des endpoints documentés](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Documentation-de-l'API)

## Principes de nommage  
kebab-case : pour les URLs  
CamelCase : pour les paramêtres en query String et les ressources

### Exemple :
Récupérer les BDs de la base de données:  
![image](https://user-images.githubusercontent.com/71312500/158203342-a00221b3-d70a-4b4c-8fe2-21782866a0e9.png)

  
## Technologie utilisée  
Express : Framework standard basé sur NodeJS, utilisé pour la gestion des endpoints  
Mongoose : Bibliothèque de programmation javascript orientée objet, utilisée dans la liaison avec la base de données MongoDB  
  
## Outils  
Virtual Studio Code: Editeur de texte  
PostMan API : Outils de test d'API  
 

# Base de données : Mongo DB
1. Justification du choix  
**MERN** stack : (**M**)ongoDB (**E**)xpress (**R**)eact (**N**)odeJS  
Nous justifions donc le choix de MongoDB par l'utilisation d'un MERN stack  

## Diagrammes
[Schémas EA / Relationnel de la DB]  
  
[Texte expliquant les diagrammes et justifiant les choix de conception]  
  

# Frontend 

**[Technologie(s) choisie(s)]**

1. Justification du choix du framework JS

2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

3. Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]