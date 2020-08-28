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

Pour vérifier que le serveur mail fonctionne, la commande netstat -ntulp est utile. Il faut vérifier que les ports des services Imap, SMTP et pop3 sont sur écoute. 
## Configuration:
La seule manière de configurer le serveur mail est de modifier le ficher .env et env-servermail. 
* .env sert à configurer le docker.compose.yml
* env-servermail sert à configurer les protocols, mécanismes anti-spams,etc....
> Generate d'un clé DKIM:
* sudo ./setup.sh config dkim. Mettre la clé se trouvant dans "/config/opendkim/keys/wt7.ephec-ti.be/mail.txt" dans les fichiers de zone du service dns. 
## Maintien:
Pour le maintien du serveur mail, celui-ci propose plusieurs commandes de gestions d'utilisateurs. Il est aussi possible d'utiliser un software de boîte de messagerie tel que Messagerie Thunderbird. 
> Gestions des utilisateurs: 
* Créer un utilisateur : sudo ./setup.sh email add <"user@domain"> [<"password">] 
* Supprimer un utilisateur  : sudo ./setup.sh email del <"user@domain">
* Lister les utilisateurs enregistrés = sudo ./setup.sh email list
## S'assurer du bon fonctionnement:
> Container docker running: 
* docker ps 
> Pour vérifier les ports sur écoute: 
* netstat -ntulp 
## Troubleshooting:
> Pour les services Imap, pop3 et smtp, les messages de log et d'erreurs se trouvent dans:
* /var/log/mail.log
* /var/log/mail.err
* /var/log/syslog