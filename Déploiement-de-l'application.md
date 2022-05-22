# Choix du serveur d'hébergement

Le serveur choisi pour le déploiement est un vps OVH. Ceci est une solution temporaire sachant que le client a déjà un serveur mais nous n'y avons pas encore accès. Peut-être un jour...

### Configuration matérielle 
- 1 vCore
- 2 Go
- 40 Go SSD NVMe

### Prix 
Le VPS est hébergé chez OVH pour un abonnement mensuel de 5 € / mois 

### Garantie 
OVH garantie l'intégralité de ses serveurs avec une garantie matérielle par SLA, qui assure un service stable et continu, ainsi qu'un système de sauvegarde régulière de données afin de ne jamais perdre l'accès au serveur.


# Technique de déploiement

L'idée de déploiement continue sur notre Github nous a traversé l'esprit, mais en terme de timing, l'implémentation d'un script yml n'a pas pu se faire.  
Nous avons donc déployer manuellement le site web sur le VPS en suivant les étapes ci-dessous:  
##### Déploiement du Frontend  
- Se connecter au VPS 
- Cloner le repo sur le VPS avec `git clone https://github.com/TommyRiquet/Dev3-GP11-Jaune2.git`  
- Se rendre dans le dossier /Frontend et faire un `npm run build `  
- Copier les fichiers du dossier /build dans le dossier /var/www/html d'nginx  
##### Déploiement du Backend  
- Se connecter au VPS  
- Cloner le repo sur le VPS avec `git clone https://github.com/TommyRiquet/Dev3-GP11-Jaune2.git`  
- Se rendre dans le dossier /Backend et executer le Dockerfile avec `docker build . -t backend-image`
- Exécuter l'image du docker avec `docker run --name jaune2backend backend-image`


[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]