# Service VOIP

## Installation:
@TODO commandes de type "Git clone" ou "Docker run", vraiment expliquer comment le lancer 
## Configuration:
Tous les fichiers de config de VoIP se trouvent dans **etc/asterisk** sur le vps

Nosu avons du configurer les fichiers souvent pour un bon fonctionnement:
* **extensions.conf**  <br> Ce fichier contient le plan de numérotation et la logique que celui-ci doit respecter. Il consiste en plusieurs contextes qui représentent des plan de numérotation différent en fonction des contraintes demandées ainsi que dépendemment de l'user.
* **sip.conf** <br> Ce fichier contient la configuration de base du protocle SIP d'asterisk.
* **queues.conf** <br> Ce fichier est utilisé pour configurer le système de file d'attente pour les appels. On le configure par exemple pour permettre un appel groupé sur un service afin d'atteindre la première personnes disponible.
* **users.conf** <br> Ce fichier est le fichier de configuration de base pour définir les users et leurs modes de fonctionnement.
* **voicemail.conf** <br> Ce fichier est utilisé pour configurer les boites vocales des users.
* **logger.conf** <br> Ce fichier permet de configurer les logs d'asterisk ainsi que leur niveau de verbosité (c-à-d, la quantité d'informations fournies).
<br><br> Asterisk contient beaucoup de fichiers supplémentaires (+- 125 au total) que nous pouvons configurer, mais n'ont pas été utiles dans le cadre de ce projet.
## Maintien:
@TODO Expliquer comment le maintenir (ajout d'utilisteur, etc)
## S'assurer du bon fonctionnement:
@TODO Procédure de validation de monitoring, repris du rapport technique
## Troubleshooting:
@TODO Ou trouver l'information de troubleshhosting en cas de probleme (logs, etc)
