# Service Mail

## Installation:
Pour ce service, nous utiliserons une image Docker contenant beaucoup d'outils. Dans notre cas, on utilisera majoritairement Postfix et dovecot.

**Attention**, tous les fichiers crées doivent être dans le même dossier. 
 
> Pull L'image du serveur mail:
* sudo docker pull tvial/docker-mailserver:latest
> Télécharger le fichier setup.sh:
* sudo curl -o setup.sh https://raw.githubusercontent.com/tomav/docker-mailserver/master/setup.sh + chmod a+x ./setup.sh
> Télécharger le fichier docker-compose.yml:
* sudo curl -o docker-compose.yml https://raw.githubusercontent.com/tomav/docker-mailserver/master/docker-compose.yml.dist
> Télécharger le fichier .env:
* sudo curl -o .env https://raw.githubusercontent.com/tomav/docker-mailserver/master/.env.dist
> Télécharger the env-mailserver
* sudo curl -o env-mailserver https://raw.githubusercontent.com/tomav/docker-mailserver/master/env-mailserver.dist
> Démarrer le serveur mail
* docker-compose up -d mail

Pour vérifier que le serveur mail, fonctionne
## Configuration:
@TODO expliquer comment le configurer
## Maintien:
@TODO Expliquer comment le maintenir (ajout d'utilisteur, etc)
## S'assurer du bon fonctionnement:
@TODO Procédure de validation de monitoring, repris du rapport technique
## Troubleshooting:
@TODO Ou trouver l'information de troubleshhosting en cas de probleme (logs, etc)