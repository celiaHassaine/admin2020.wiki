# Service VOIP

## Installation:
@TODO commandes de type "Git clone" ou "Docker run", vraiment expliquer comment le lancer 
## Configuration:
Tous les fichiers de config de VoIP se trouvent dans **etc/asterisk** sur le vps

Nosu avons du configurer les fichiers souvent pour un bon fonctionnement:
* **extensions.conf**  <br> Ce fichier contient le plan de numérotation et la logique que celui-ci doit respecter. Il fonctionne avec les contextes et définit les numérotations des appels à travers des "extensions"
* **sip.conf** <br> Ce fichier contient la configuration de base du protocle SIP d'asterisk.
* **queues.conf** <br> Ce fichier est utilisé pour configurer le système de file d'attente pour les appels. On le configure par exemple pour permettre un appel groupé sur un service afin d'atteindre la première personnes disponible.
* **users.conf** <br> Ce fichier est le fichier de configuration de base pour définir les users et leurs modes de fonctionnement.
* **voicemail.conf** <br> Ce fichier est utilisé pour configurer les boites vocales des users.
* **logger.conf** <br> Ce fichier permet de configurer les logs d'asterisk ainsi que leur niveau de verbosité (c-à-d, la quantité d'informations fournies).
<br><br> Asterisk contient beaucoup de fichiers supplémentaires (+- 125 au total) que nous pouvons configurer, mais n'ont pas été utiles dans le cadre de ce projet.
## Maintien:
Pour ajouter un téléphone au serveur VoIP il suffit d'ajouter un SIP, pour faire ceci vous devez aller dans le fichier **users.conf** et de suivre la logique déja présente. Une fois que le SIP est crée nous pouvons aller dans la console et mettre <code> sip reload </code> pour le voir apparaitre et pouvoir se connecter. <br><br> Ensuite pour que celui ci soit connecté au reste du réseau et puisse faire des appels il faut aller dans le fichier **extensions.conf**, mais je conseillerais de laisser quelqu'un qui s'y connaisse le faire.
## S'assurer du bon fonctionnement:
Une fois le serveur lancé et sur le vps on peut utiliser <code> asterisk -r </code> pour accéder à la console, de la plusieurs commandes s'offrent à nous:
* <code> sip show peers </code> <br> Pour verifier tous les SIP et la si ceux ci sont connecté à un phone/softphone. 
* <code> queue show [NOM DE LA QUEUE] </code> Pour verifier si des gens sont dans la queue et prêt a prendre notre appel.
## Troubleshooting:
Vous pouvez trouver les tous les logs de asterisk sur **/var/logs/asterisk**
Il est aussi possible quant on est dans la console de placer un mode debug avec la commande <code> core set debug 5 </code> 
