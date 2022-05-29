# Analyse de la sécurité

## Biens à protéger

Les éléments importants à sécuriser sont : 
- Le code
- la base de données
- le serveur
- l'API

## Risques

- Defacing
C'est une attaque informatique qui consiste à exploiter une faille d'un site web pour en changer le contenu, souvent la page d'accueil.

- DDoS (Distributed Denial of Service)
Le but d'une attaque de type DDos est de rendre indisponible un service en submergeant toute la bande passante afin d'empêcher les utilisateurs de l'utiliser.

- Mitm (Man In The Middle)
Une tierce personne accède aux communications entre deux autres sans qu'elles ne s'en rendent compte. L'attaquant a dès lors la possibilité de lire mais aussi de modifier les messages.

- Spear phisphing
Il s’agit d’envoyer des emails fortement personnalisés pour inciter un utilisateur à partager des informations personnelles, comme des identifiants à l'aide d'un lien URL vers un formulaire Web.

- Virus
Bon nombre de ces programmes malveillants peuvent créer des portes dérobées dans le système ce qui permet à leurs auteurs d'avoir accès des informations importantes.

- Injection SQL
Elle permet d'exploiter les failles de sécurité des applications qui ont une interaction avec une base de données. Le but est d'injecter dans la requête SQL en cours un morceau de requête non prévu par le système et pouvant en compromettre la sécurité.

## Contre-mesures

### Ce qui a été fait

#### Sécuriser le serveur contre les attaques par force brute
Un logiciel comme fail2ban analyse les logs à la recherche de tentatives répétées de connexions afin de bannir l'adresse ip de la source responsable de ces tentatives.

### Installation d'un reverse Proxy
Le reverse Proxy, placé entre le serveur et Internet, protège le serveur d'une attaque provenant d'utilisateurs malveillants qui pourraient insérer un code pour accéder à la base de données.

#### Pare-feu
Le pare-feu annalyse spécifiquement le trafic Web et bloque toute tentative d'exploitation de vulnérabilités. Il fonctionne à la fois comme un antivirus et comme un antimalware. Nous avons installé UFW car il est extrêmement simple et rapide à installer.

#### Changer le port SSH
En définissant un port différent (22 par défaut), on minimise le risque d'accès non désiré.

#### Limiter et sécuriser les accès
Les mots de passe sont suffisamment sécurisés et le nombre de personnes ayant un accès admin est restreint.

### Ce qu'il reste à faire

#### Sécurisation du site en mettant en place https
Bien que la mise en place d'https ne soit pas très compliquée, il nous faut néanmoins un nom de domaine afin d'obtenir les certificats requis.

#### AntiVirus :
Pour contrer les virus et autres logiciels malveillants, il faut envisager l'installation d'un antivirus complet de nouvelle génération. À voir avec ce qui est déjà mis en place avec le serveur actuel du client.

#### Mettre à jour le serveur régulièrement
Les nouvelles mises à jour contiennent souvent des correctifs pour les vulnérabilités identifiées dans les versions précédentes ainsi que des nouvelles fonctionnalités et améliorations de sécurité. Il était prévu d'automatiser la mise à jour régulière du serveur mais par manque de temps, cela n'a pu être réalisé.

#### Tests d'intrusion
Simulation d'une attaque dans le but de détecter les vulnérabilités. Encore une fois par manque de temps, ceci n'a pu être réalisé bien qu'il existe des outils gratuits et open source tels que Owasp Zap ou Arachni qui aurait pu faire l'affaire.

## Suivi de la sécurisation
Au quotidien, il faut vérifier les dossiers modifiés. Il faut également assurer l'organisation des tests de sécurité réguliers.
Pour cela, une automatisation est nécessaire mais comme déjà dit plus haut, nous n'avons pas eu le temps matériel de nous pencher sérieusement sur la question.  
Une fois que nous aurons réglé la question de l'automatisation de la surveillance et de la maintenance, il est à décider avec le client dans quelle mesure il est prêt à assumer la continuité du projet car certains d'entre nous sont prêts à assurer ces fonctions mais la période de gratuité arrive à son terme. 

# Cadre légal

## Contraintes légales

### Le consentement « explicite » et « positif » : 

- Contrainte : 

La RGPD stipule qu’il est nécessaire d’avoir un consentement dit explicite et positif pour utiliser et/ou stocker les données d’un utilisateur. 

- Ce qui a été mis en œuvre : 

Pour l’instant, les cookies ne sont pas nécessaires sur notre site. Aucun des champs remplissable n’est préremplit, par exemple la case pour suivre la newsletter n’est pas pré cochée. L’utilisateur a les pleins droits sur les données qu’il souhaite donner sur notre site. Si l’utilisateur souhaite s’inscrire et complète le formulaire, il accepte d’envoyer et de stocker son nom, prénom et adresse mail sur la base de données de notre site. 

### Le droit à l’effacement (version allégée) (article 17) 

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
Il est clair que la sécurisation qui a été mise en place est assez légère et insuffisante. 
Une fois de plus, d'un point de vue temps, il nous a été impossible de creuser les différentes solutions expliquées ci-dessus. Il nous manque également quelques notions juridiques pour pouvoir être exhaustifs.
De plus, nous étions censés pouvoir avoir accès au serveur déjà en place chez le client mais, dû à de nombreuses complications, nous avons dû nous rabattre sur un plan B en dernière minute. 

## Sources

https://fr.wikipedia.org/wiki/Attaque_par_d%C3%A9ni_de_service
https://fr.wikipedia.org/wiki/Injection_SQL
https://www.lesassisesdelacybersecurite.com/Le-blog/Glossaire/Defiguration-Defacing#:~:text=La%20d%C3%A9figuration%20de%20sites%20web,sa%20page%20d'accueil).
https://github.com/CardinPatson/SysAdmin/wiki
https://www.journaldunet.com/solutions/dsi/1493351-cinq-bonnes-pratiques-pour-securiser-son-site-web/
https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-20-04-fr
https://fr.wikipedia.org/wiki/Attaque_de_l%27homme_du_milieu
