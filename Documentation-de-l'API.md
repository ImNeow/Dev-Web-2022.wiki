# Résumé des ressources  

# Ressources
## Récupérer des Livres
#### Description : La ressource est une liste de toutes les BDs de la boutique
```
 GET /books/getBooks?<type><nbr>
```
=> renvoie (nbr) livres de type (type) au format Json
#### Exemple :  
##### Requête :  
`http://localhost:3001/books/getBooks?type=BD&&nbr=5`  
##### Réponse :  
![image](https://user-images.githubusercontent.com/71312500/158601311-371fcf0c-8d00-4c32-b2d3-bea590bf4af2.png)  

#### Description : La ressource est une BD de la boutique
```
 GET /getBook/<isbn>
```
=> renvoie un livre correspondant à l'ISBN au format Json
#### Exemple :  
##### Requête :  
`http://localhost:3001/books/getBook?ISBN=220300116`  
##### Réponse :  
![image](https://user-images.githubusercontent.com/71312500/158602076-56d45372-3599-4d96-92db-af37bd470d14.png)
