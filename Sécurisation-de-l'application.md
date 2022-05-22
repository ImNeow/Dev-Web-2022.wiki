# Analyse de la sécurité

## Biens à protéger

Les éléments importants à sécuriser sont : 
- Le code
- la base de données
- le serveur
- l'API

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code, 
- la DB ---> Docker
- et le serveur ---> Fail2ban, les clés SSH, HTTPS
- l'API ---> 

## Risques

Attaque par déni de service (DDoS)

Virus

Injection SQL

Hameçonnage

Defacing

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

## Contre-mesures

#### Mettre à jour le serveur régulièrement
Les nouvelles mises à jour contiennent souvent des correctifs pour les vulnérabilités identifiées dans les versions précédentes ainsi que des nouvelles fonctionnalités et améliorations de sécurité.

#### Utiliser l'authentification par clé publique pour SSH
Une clé ssh comporte plus de bits qu'un mot de passe et est donc plus sécurisée.

#### Changer le port SSH
En définissant un port différent (22 par défaut), on minimise le risque d'accès non désiré.

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

### Le consentement « explicite » et « positif » : 

- Contrainte : 

La RGPD stipule qu’il est nécessaire d’avoir un consentement dit explicite et positif pour utiliser et/ou stocker les données d’un utilisateur. 

- Ce qui a été mis en œuvre : 

Pour l’instant, les cookies ne sont pas nécessaires sur notre site. Aucun des champs remplissable n’est préremplit, par exemple la case pour suivre la newsletter n’est pas pré cochée. L’utilisateur a les pleins droits sur les données qu’il souhaite donner sur notre site. Si l’utilisateur souhaite s’inscrire et complète le formulaire, il accepte d’envoyer et de stocker son nom, prénom et adresse mail sur la base de données de notre site. 

### Le droit à l’effacement (version allégée du [droit à l'oubli](https://fr.wikipedia.org/wiki/Droit_%C3%A0_l%27oubli)) (article 17) 

- Contrainte : 

L’utilisateur doit pouvoir à tout moment effacer complètement ses données de notre site. 

- Ce qui a été mis en œuvre : 

Pour l’instant nous n’avons pas eu le temps d’implémenter cette fonctionnalité, elle est prévue dans le futur planning de développement. La user story est écrite mais pas encore implémentée suite à un manque de temps.  

### Le droit à la portabilité des données personnelles (article 20) 

- Contrainte : 

Les utilisateurs doivent, à tout moment, pouvoir visualiser de manière lisible et compréhensible, les informations stockées à leur propos sur le site. 

- Ce qui a été mis en œuvre : 

Les utilisateurs ont une page réservée sur le site, une fois inscrit, où ils peuvent afficher toutes les informations qu’ils ont fournies au site : la page compte. 

### Les principes de « protection des données dès la conception » et de « sécurité par défaut » (article 25) 

- Contrainte : 

Lorsqu’une application ou un site web est développé, il est nécessaire de tenir compte, dès le début de la conception, de la privatisation et de la sécurisation des données utilisateurs stockés sur le site. 

- Ce qui a été mis en œuvre : 

Pour l’instant les données sont lisibles en clair sur le site si la route précise est sélectionnée dans la barre de recherche. Avant de parler de mise en production du site chez le client, nous apporterons un chiffrement des données utilisateurs. Le problème ayant été rencontré en fin de conception du projet suite à notre manque d’expérience, le temps restant n’était pas assez grand que pour nous permettre de combler cette lacune dans les délais impartis. 


# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
