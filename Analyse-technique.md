# Architecture 
 
![image](https://user-images.githubusercontent.com/71312500/158072823-770e44df-a659-4d29-a451-6e33561cb84a.png)
  
La structure du projet est divisé en 2 parties ;  
-Le Frontend  (en rouge)  
-Le Backend   (en bleu)  


# Backend

**Node JS**

1. Justification du choix 

Nous avons décidé de faire du MERN¹. Ça nous permet de tout faire en Javascript que ça soit frontend ou backend. Si nous avions utilisé par exemple, du PHP, l'affaire aurait été corsée pour un effet semblable². 

1 - https://www.mongodb.com/mern-stack  
2 - https://doit.software/blog/nodejs-vs-php  

2. Organisation du code  
![image](https://user-images.githubusercontent.com/71312500/158073738-9fbfb572-1747-445d-92fa-3e4aa2bb2c7f.png)
  
Le fichier "api.js" est utilisé pour faire la liaison entre la DB MongoDB et le Frontend.  
Le dossier "models" est utilisé pour stocker les différents schémas employés lors de la communication avec la base de données.

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Le frontend va faire une requête à l'API pour avoir, par exemple, des liens vers les images des livres et l'API va demander à la base de données qui va lui renvoyer les liens vers les images. L'API ensuite renvoie cela au site web qui va les afficher.

# API  
[Lien vers la liste des endpoints documentés](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Documentation-de-l'API)

1. **Principes de nommage**  
  
2. **Technologie utilisée**  
Express : Gestion des endpoints  
Mongoose : Liaison avec la base de données MongoDB  
  
3.  **Outils**  
Virtual Studio Code: Editeur de texte  
PostMan API : Outils de test d'API  
 

# Base de données : Mongo DB
1. Justification du choix  
**MERN** stack : (**M**)ongoDB (**E**)xpress (**R**)eact (**N**)odeJS  
Nous justifions donc le choix de MongoDB par l'utilisation d'un MERN stack  

2. Diagrammes
![image](https://user-images.githubusercontent.com/93135833/158038214-0fac5065-6259-49b7-b315-539fa0a8ccc6.png)
Dans notre base de données de test, intitulée "Jaune2", nous avons une table "bd_images" dans lequel nous stockons différentes Bandes dessinées un champ "name" pour le nom de la bd et "link" pour le lien vers l'image.  
  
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