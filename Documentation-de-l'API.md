# Résumé des ressources  

# Ressources
## Gestion des Livres
#### Description : La ressource est une liste de toutes les BDs de la boutique
```
 GET /books/getBooks?<type><nbr>
```  
nbr : Nombre de livres reçus  
type : Type des livres reçus  
=> renvoie (nbr) livres de type (type) au format Json
#### Exemple :  
##### Requête :  
`http://localhost:3001/books/getBooks?type=BD&&nbr=5`  
##### Réponse :  
![image](https://user-images.githubusercontent.com/71312500/158601311-371fcf0c-8d00-4c32-b2d3-bea590bf4af2.png)  

#### Description : La ressource est une BD de la boutique
```
 GET /books/getBook/<isbn>
```  
isbn : ISBN du Livre  
=> renvoie un livre correspondant à l'ISBN au format Json
#### Exemple :  
##### Requête :  
`http://localhost:3001/books/getBook?ISBN=220300116`  
##### Réponse :  
![image](https://user-images.githubusercontent.com/71312500/158602076-56d45372-3599-4d96-92db-af37bd470d14.png)  
  
#### Description : Requête POST pour envoyer des livres 
```
 POST /books/addBook?<type><name><link>
```  
type : Type des livres reçus  
name : Nom de la BD  
link : Lien vers l'image du Livre    
=> renvoie 'Book ajouté' lorsque la requête se passe sans erreur, sinon renvoie l'erreur 
#### Exemple :  
##### Requête :  
![image](https://user-images.githubusercontent.com/71312500/158606325-95ad1417-98f6-45bc-8509-a16429585414.png)  
##### Réponse :  
![image](https://user-images.githubusercontent.com/71312500/158606381-c2d3de79-b806-43e3-82b6-9115f04b72d4.png)