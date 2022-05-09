# Présentation globale des tests

Jest est un framework de test JavaScript maintenu par Meta, basé sur la simplicité et la prise en charge des grandes applications Web. Il est utilisé pour tester des projets utilisant Babel, Node.js, React ... Ce qui est notre cas.
Jest est très utilisé en Javascript car il permet la réalisation de plein de type de test, unitaires, intégration, end-to-end etc.

## Tests unitaires : Bilan

### Nombre de test  
48

### Méthodologie pour le choix des valeurs d'input  
Nous avons testé avec tout les types de paramètres possibles pour chaque fonction

### Tableaux input/ Output  
#### Test N°1-11 (Registration - checkNameValidity)
|Input|Output|
|---|---|
| "Kevin", "Keurvels" | true |
| "Kevin4", "Keurvels" | false|
| "Kevin", "Keurvels4" | false|
| 5, "Keurvels" | false|
| "Kevin4", 4 | false|
| true, "Keurvels" | false|
| "Kevin4", true | false|
| undefined, "Keurvels" | false|
| "Kevin4", undefined | false|
| undefined, "Keurvels" | false|
| "Kevin", undefined| false|
#### Test N°12-16 (Registration - isNameCharactersEnough)
|Input|Output|
|---|---|
| "Kevin", "Keurvels" | true |
| "K", "Keurvels" | false|
| "Kevin", "K" | false|
| "", "Keurvels" | false|
| "Kevin", "" | false|
#### Test N°17-19 (Registration - isEmailCharactersEnough)
|Input|Output|
|---|---|
| "k.keurvels@students.ephec.be" | true |
| "k@st" | false|
| "" | false|
#### Test N°20-23 (Registration - checkEmailValidity)
|Input|Output|
|---|---|
| "k.keurvels@students.ephec.be" | true |
| "k.keurvels.students.ephec.be" | false|
| "@students.ephec.be" | false|
| "k.keurvels@" | false|
#### Test N°24-31 (Registration - checkPasswordValidity)
|Input|Output|
|---|---|
| "password", "password" | true |
| "password", "passworr" | false|
| 4, 4 | true|
| 4, 7 | false|
| false, false | true |
| true, false | false|
| "", "" | true|
| "password", "" | false|
#### Test N°32-34 (Registration - isNewsletterBoolean)
|Input|Output|
|---|---|
| true | true |
| "true" | false|
| 4 | false|  


#### Test N°35-36 (CustomTable - Affichage du nom)  

|Input|Output|
|---|---|
| "Test" | "Test" |
| "" | "Nom Incorrect" |  

#### Test N°37-41 (CustomTable - Affichage du lien)  

|Input|Output|
|---|---|
|"https://www.test.com/imagetest1.jpg" | "https://www.test.com/imagetest1.jpg"|
| "ttps://www.test.com/imagetest2.jpg"| "Lien Incorrect" |
| " "| "Lien Incorrect" |
|"www.test.com" | "Lien Incorrect" |
| "https://www.test.com/imagetest1.jg"| "Lien Incorrect" |


#### Test N°42-43 (CustomTable - Affichage du type)  

|Input|Output|
|---|---|
| "statuette"| "statuette" |
| "typeIncorrecte"| "Type Incorrect" |

#### Test N°44-45 (CustomTable - Affichage de la description)  

|Input|Output|
|---|---|
| "Test description"| "Test description" |
| " "| "Description Incorrecte" |


#### Test N°46-48 (CustomTable - Affichage des prix)  

|Input|Output|
|---|---|
| 10 | 10 |
| -1 | "Prix Incorrect" |
| 0 | "Prix Incorrect" |




### Code Coverage 

### Lien vers le code des tests
Les Tests unitaires du Frontend se trouvent dans le dossier `/Frontend/test/testUnitaire` ([Voir Dossier](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/tree/V0.1/Frontend/test/testUnitaire))


## Tests d'intégration : Bilan 

### Nombre de test  
44

### Méthodologie pour le choix des valeurs d'input 
Nous avons testé avec tous les types de paramètres possibles pour chaque fonction mise à part ceux couvert par d'autres type de restrictions (Ex: DB qui oblige un int,...)

### Tableaux input/ Output  
#### Test N°1-3 (Bedetheque - Affichage du nom du livre)  
|Input|Output|
|---|---|
| "Tintin au Tibet" | "Tintin au Tibet" |
| " " |"Nom Introuvable |
| "Ce nom de carte est beaucoup trop grand pour être affiché correctement dans la page Objet du site web de la librairie Jaune2" | "Ce nom de carte est beaucoup trop grand pour être affiché correctement dans la page Objet du site..." |

#### Test N°4-7 (Bedetheque - Affichage du lien du livre)  
|Input|Output|
|---|---|
|"123"|"/details/book/123" |
| "|{@[[^{#^{["|"/PageNotFound"|
| " "|"/PageNotFound"|
| "-123"|"/PageNotFound"|

#### Test N°8-12 (Bedetheque - Affichage de l'image du livre )  
|Input|Output|
|---|---|
|"https://www.test.com/imagetest1.jpg" | "https://www.test.com/imagetest1.jpg"|
| "ttps://www.test.com/imagetest2.jpg"| "imageNotFound" |
| " "| "imageNotFound" |
|"www.test.com" | "imageNotFound" |
| "https://www.test.com/imagetest1.jg"| "imageNotFound" |

#### Test N°13-16 (Bedetheque - Affichage du prix du livre)  
|Input|Output|
|---|---|
| 1 | 1€ |
|0 | "Prix indisponible"|
| -10.5|"Prix indisponible" |
| -1 | "Prix indisponible"|


#### Test N°17-19 (Objet - Affichage du nom de l'objet)  
|Input|Output|
|---|---|
| "Obélix et son menhir" | "Obélix et son menhir" |
| " " |"Nom Introuvable |
| "Ce nom de carte est beaucoup trop grand pour être affiché correctement dans la page Objet du site web de la librairie Jaune2" | "Ce nom de carte est beaucoup trop grand pour être affiché correctement dans la page Objet du site..." |

#### Test N°20-23 (Objet - Affichage du lien de l'objet )  
|Input|Output|
|---|---|
|"123"|"/details/objets/123" |
| "{@[[^{#^{["|"/PageNotFound"|
| " "|"/PageNotFound"|
| "-123"|"/PageNotFound"|

#### Test N°24-28 (Objet - Affichage de l'image de l'objet)  
|Input|Output|
|---|---|
|"https://www.test.com/imagetest1.jpg" | "https://www.test.com/imagetest1.jpg"|
| "ttps://www.test.com/imagetest2.jpg"| "imageNotFound" |
| " "| "imageNotFound" |
|"www.test.com" | "imageNotFound" |
| "https://www.test.com/imagetest1.jg"| "imageNotFound" |

#### Test N°29-32 (Objet - Affichage du prix de l'objet)  
|Input|Output|
|---|---|
| 1 | 1€ |
|0 | "Prix indisponible"|
| -10.5|"Prix indisponible" |
| -1 | "Prix indisponible"|

#### Test N°33-35 (Curiosite - affichage du nom de la curiosité)  
|Input|Output|
|---|---|
| Largo Winch | Largo Winch |
|"" | "Nom introuvable"|
| "Ce nom de carte est beaucoup trop grand pour être affiché correctement dans la page Curiosite du site web de la librairie Jaune2", | "Ce nom de carte est beaucoup trop grand pour être affiché correctement dans la page Curiosite du ..." |

#### Test N°36-39 (Curiosite - Vérification du lien vers la page détail )  
|Input|Output|
|---|---|
|"111" | "/details/curiosite/111"|
| "@#@@|[[^^"| "/PageNotFound" |
| " "| "/PageNotFound" |
|"-145" | "/PageNotFound" |

#### Test N°40-44 (Curiosite - Affichage de l'image de curiosité)  
|Input|Output|
|---|---|
|"https://www.test.com/imagetest1.jpg" | "https://www.test.com/imagetest1.jpg"|
| "ttps://www.test.com/imagetest2.jpg"| "imageNotFound" |
| " "| "imageNotFound" |
|"www.test.com" | "imageNotFound" |
| "https://www.test.com/imagetest1.jg"| "imageNotFound" |


### Code Coverage 

### Lien vers le code des tests
Les Tests d'intégration du Frontend se trouvent dans le dossier `/Frontend/test/testIntegration` ([Voir Dossier](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/tree/V0.1/Frontend/test/testIntegration))


## Bilan général des tests

Tous les tests ont été écrits mais n'ont pas pu être testés à cause d'une erreur inconnue lors du lancement de ses derniers. Le message d'erreur est **"Jest encountered an unexpected token"** et même un test d'une fonction ajoutant 1 à un paramètre nous retourne une erreur.

### Bilan personnel de la réalisation des tests de l'US implémentée.
### Marina Quadu
J'ai fait des tests d'intégration pour les objets en utilisant des mocks dont je ne comprenais pas le principe au début mais j'ai pu compter sur mes collègues de travail pour m'expliquer. L'exécution des tests ne fonctionne pas pour l'instant mais on va finir par trouver pourquoi.
### Quentin Laruelle
J'ai écrit des tests d'intégration en me basant sur les explications de mes camarades. Ne voyant pas par où commencer les tests sur ce projet, la plus grande partie du temps accordée à leur réalisation a été d'imaginer sur quelle partie effectuer les tests. Heureusement que mes camarades ont pu m'aiguiller et m'expliquer le processus.
### Tommy Riquet
J'ai écrit les tests d'intégration pour la Bedetheque et les tests unitaire pour le composant "CustomTable", et même si intégration d'un mock m'était jusque la complètement inconnue, je pense bien m'en être sorti.  
Le problème d'exécution des tests est fort dommage.

#### Kevin Keurvels
J'ai essayé de faire le plus de tests possibles (pour la US sur l'inscription) en testant les différentes fonctions qui testent que les données entrées respectent bien les règles. Le problème du lancement des tests est dommage mais tout les tests passent car je les ai testés directement depuis le formulaire et les messages, disant que je ne respectais pas les règles, sont bien apparus comme prévu.

# Tests individuels

## Kevin Keurvels
[Lien vers le bilan personnel de la réalisation des tests de l'US implémentée. ](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Impl%C3%A9mentation#bilan-kevin-keurvels)  
[Lien vers le code de test produit par l'étudiant](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/blob/V0.1/Frontend/test/testUnitaire/registration.test.js)  
[Lien vers le tableau de valeurs input/output utilisées pour chaque test (tests 1-30)](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l'application#tableaux-input-output)

## Marina Quadu
[Lien vers le bilan personnel de la réalisation des tests de l'US implémentée. ](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Impl%C3%A9mentation#bilan-marina-quadu)<br> 
[Lien vers le code de test produit par l'étudiant](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/blob/V0.1/Frontend/test/testIntegration/objet.test.js)<br>
[Lien vers le tableau de valeurs input/output utilisées pour chaque test d'intégration(tests 17-32)](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l%27application/_edit#tableaux-input-output-1)

## Quentin Laruelle

[Lien vers le bilan personnel de la réalisation des tests de l'US implémentée. ](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l%27application/_edit#quentin-laruelle)  
[Lien vers le code de test produit par l'étudiant](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/blob/V0.1/Frontend/test/testIntegration/curiosite.test.js)  
[Lien vers le tableau de valeurs input/output utilisées pour chaque test d'intégration(tests 33-44)](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l%27application/_edit#test-n33-35-curiosite---affichage-du-nom-de-la-curiosit%C3%A9)  

## Tommy Riquet

[Lien vers le bilan personnel de la réalisation des tests de l'US implémentée. ](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Impl%C3%A9mentation#bilan-tommy-riquet)  
[Lien vers le code de test produit par l'étudiant](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/blob/V0.1/Frontend/test/testIntegration/bedetheque.test.js)  
[Lien vers le tableau de valeurs input/output utilisées pour chaque test unitaire(tests 30-44)](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l%27application/_edit#tableaux-input-output-1)  
[Lien vers le tableau de valeurs input/output utilisées pour chaque test d'intégration(tests 1-16)](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l%27application/_edit#tableaux-input-output-1)


