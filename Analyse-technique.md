# Architecture 

[Schéma représentant l'architecture de l'application Web]  
![image](https://user-images.githubusercontent.com/93135833/158037421-2e93ac3d-49bd-4589-a9ae-da72b8ad9e52.png)
  
  Nous pouvons voir  les fichiers utilisés pour le backend et ceux pour le frontend
[Explication textuelle du schéma]

# Backend

**Node JS**

1. Justification du choix 

Nous avons décidé de faire du MERN¹. Ça nous permet de tout faire en Javascript que ça soit frontend ou backend. Si nous avions utilisé par exemple, du PHP, l'affaire aurait été corsée pour un effet semblable². 

1 - https://www.mongodb.com/mern-stack  
2 - https://doit.software/blog/nodejs-vs-php  

2. Organisation du code  
![image](https://user-images.githubusercontent.com/93135833/158037893-a02894a8-2c95-44d2-a485-3ab2d60377e0.png)
  
Le fichier api.js fait la communication entre la MongoDB et le site web. Le Image.js est le modèle pour utiliser pour parler avec la base de données.

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

Le frontend va faire une requête à l'API pour avoir, par exemple, des liens vers les images des livres et l'API va demander à la base de données qui va lui renvoyer les liens vers les images. L'API ensuite renvoie cela au site web qui va les afficher.
# API
Nous avons utilisé Express pour router les endpoints. Nous utilisons aussi Mongoose pour faire le lien vers la base de données.
[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : Mongo DB
1. Justification du choix 
Pour continuer dans notre système de MERN, expliqué ci-dessus, nous avons décidé d'utiliser MongoDB.
2. Diagrammes
![image](https://user-images.githubusercontent.com/93135833/158038214-0fac5065-6259-49b7-b315-539fa0a8ccc6.png)
  Dans notre db intitulée "Jaune2", nous avons une table "bd_images" dans lequel nous avons un champ "name" pour le nom de la bd et "link" pour le lien vers l'image.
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