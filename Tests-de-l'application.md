# Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

Jest est un framework de test JavaScript maintenu par Meta, basé sur la simplicité et la prise en charge des grandes applications Web. Il est utilisé pour tester des projets utilisant Babel, Node.js, React ... Ce qui est notre cas.
Jest est très utilisé en Javascript car il permet la réalisation de plein de type de test, unitaires, intégration, end-to-end etc.

## Tests unitaires : Bilan

### Nombre de test  
30

### Méthodologie pour le choix des valeurs d'input  
Nous avons testé avec tout les types de paramètres possibles pour chaque fonction

### Tableaux input/ Output  
#### Test N°1-7 (Registration - checkNameValidity)
|Input|Output|
|---|---|
| "Kevin", "Keurvels" | true |
| "Kevin4", "Keurvels" | false|
| "Kevin", "Keurvels4" | false|
| 5, "Keurvels" | false|
| "Kevin4", 4 | false|
| true, "Keurvels" | false|
| "Kevin4", truc | false|
#### Test N°8-12 (Registration - isNameCharactersEnough)
|Input|Output|
|---|---|
| "Kevin", "Keurvels" | true |
| "K", "Keurvels" | false|
| "Kevin", "K" | false|
| "", "Keurvels" | false|
| "Kevin", "" | false|
#### Test N°13-15 (Registration - isEmailCharactersEnough)
|Input|Output|
|---|---|
| "k.keurvels@students.ephec.be" | true |
| "k@st" | false|
| "" | false|
#### Test N°16-19 (Registration - checkEmailValidity)
|Input|Output|
|---|---|
| "k.keurvels@students.ephec.be" | true |
| "k.keurvels.students.ephec.be" | false|
| "@students.ephec.be" | false|
| "k.keurvels@" | false|
#### Test N°20-27 (Registration - checkPasswordValidity)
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
#### Test N°28-30 (Registration - isNewsletterBoolean)
|Input|Output|
|---|---|
| true | true |
| "true" | false|
| 4 | false|
### Code Coverage 

### Lien vers le code des tests


[A indiquer : 
- le nombre de test, 
- la méthodologie pour le choix des valeurs d'input, 
- les tableaux input/output utilisés pour construire les tests 
- si possible la couverture des tests concernés.  
- Le lien vers le code des tests en question
]


## Tests d'intégration : Bilan 

### Nombre de test  
1

### Méthodologie pour le choix des valeurs d'input 
Aucune idée 

### Tableaux input/ Output  
#### Test N°1
|Input|Output|
|---|---|
| | |

### Code Coverage 

### Lien vers le code des tests



## Tests end-to-end : Bilan 

### Nombre de test  
1

### Méthodologie pour le choix des valeurs d'input 
Aucune idée 

### Tableaux input/ Output  
#### Test N°1
|Input|Output|
|---|---|
| | |

### Code Coverage 

### Lien vers le code des tests


## Bilan général des tests

Tout les tests ont été écrit mais n'ont pas pu être testés à cause d'une erreur inconnue lors du lancement de ses derniers. Le message d'erreur est **"Jest encountered an unexpected token"** et même un test d'une fonction ajoutant 1 à un paramètre nous retourne une erreur.

### Bilan personnel de la réalisation des tests de l'US implémentée.
### Marina Quadu
[Bilan personnel de l'implémentation des tests]
### Quentin Laruelle
[Bilan personnel de l'implémentation des tests]
### Tommy Riquet
[Bilan personnel de l'implémentation des tests]
#### Kevin Keurvels
J'ai essayé de faire le plus de tests possibles (pour la US sur l'inscription) en testant les différentes fonctions qui testent que les données entrées respectent bien les règles. Le problème du lancement des tests est dommage mais tout les tests passent car je les ai testé directement depuis le formulaire et les messages, disant que je ne respecté pas les règles, sont bien apparus comme prévu.
Bilan 
# Tests individuels

## Kevin Keurvels
[Lien vers le bilan personnel de la réalisation des tests de l'US implémentée. ](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l%27application/_edit#kevin-keurvels)  
[Lien vers le code de test produit par l'étudiant](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/blob/V0.1/Frontend/test/testUnitaire/registration.test.js)  
[Lien vers le tableau de valeurs input/output utilisés pour chaque test (tests 1-30)](https://github.com/TommyRiquet/Dev3-GP11-Jaune2/wiki/Tests-de-l'application#tableaux-input-output)

## Marina Quadu

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]
[Tableau de valeurs input/output utilisés pour chaque test]

## Quentin Laruelle

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]
[Tableau de valeurs input/output utilisés pour chaque test]

## Tommy Riquet

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]
[Tableau de valeurs input/output utilisés pour chaque test]

