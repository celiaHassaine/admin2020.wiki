# Service Web

## Installation:
Pour ce service, nous utiliserons apache2. Il suffit d'utiliser la commande 
> sudo apt-get install apache2

Tout les fichiers de configurations se trouvent dans le dossier _/etc/apache2_ et le dossier ou se trouvera les fichiers du site seront dans le dossier _/var/www_
## Configuration:
Au niveau de la configuration, il faut éditer les fichiers dans le dossiers _/etc/apache2/sites-available_. Une fois les fichiers créés et édités, il faut faire en sorte que cette configuration soit prise en compte. En effet dans ce dossier, il n'y a que les configurations "disponibles" dirons-nous. Pour appliquer ces configurations, il faut effectuer la commande 
> sudo a2ensite _nomDuFichier_.
## Maintien:
@TODO Expliquer comment le maintenir (ajout d'utilisteur, etc)
## S'assurer du bon fonctionnement:
Pour s'assurer du bon fonctionnement d'un serveur web, La solution la plus simple et de le tester directement sur la page d'un navigateur web: s'assurer que les bonnes pages soient disponible et que surtout des pages soient disponible, s'assurer que le site est bien en https grâce au certificat SSL que nous avons utilisé, s'assurer 
## Troubleshooting:
@TODO Ou trouver l'information de troubleshhosting en cas de probleme (logs, etc)
## Sécurité
La sécurité peut être assurée par plusieurs processus:
* Mettre le site en https grâce à certbot. L'installation se fait avec la commande 
> sudo apt-get install certbot

 et ensuite, pour créer un certificat SSL et l'utiliser, on utilise la commande
> sudo certbot --apache

* Dans _/etc/apache2/apache2.conf_, ajout de trois ligne à la fin pour empêcher de dévoiler les informations du serveur en cas d'erreur 404
> ServerSignature Off 

> ServerTokens Prod

> ServerName wt7.ephec-ti.be
***