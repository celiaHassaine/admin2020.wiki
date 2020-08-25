# Service DNS

## Installation:
Pour cette partie, nous avons décidé d'utiliser bind9. Son installation est assez simple. Il suffit d'entrer la commande "sudo apt-get bind9 dnsutils". la paquet bind9 va déjà installer tout les fichiers nécessaires pour une bonne configuration de DNS (ces fichiers se trouveront dans "/etc/bind") et le paquet dnsutils met à disposition des outils pour tester et débugger le service DNS.
## Configuration:
Au niveau de la configuration, Nous avons d'abord défini nos zones externe et interne dans le fichier "named.conf.local". nous avons déterminé une access list que nous avons nommé "internals". ces deux zones se trouvent dans deux views différentes ce qui facilite la configuration des options pour chaque zones (allow-transfer, allow-recursion etc.). Étant donné que nous utilisons un système de vue, nous devions également mettre les zones par défaut dans une vue que nous avons appelé "default". Ces dernières se trouvent dans le fichier named.conf.default-zones. 

Enfin, il faut créer les fichiers de zones: un pour le réseau interne et un pour le réseau externe. Nous y ajoutons les records A nécessaires pour le service web, mail et voip.

Il est très important de restart le service après chaque changement de configuration grâce à la commande "sudo service bind9 restart".
## Maintien:
@TODO Expliquer comment le maintenir (ajout d'utilisteur, etc)
## S'assurer du bon fonctionnement:
@TODO Procédure de validation de monitoring, repris du rapport technique
## Troubleshooting:
En cas de problèmes, tout est marqué dans les fichier logs "/var/log/syslog" ou utiliser la commande "sudo service bind9 status". Nous pouvons également faire appel aux outils mis à disposition par dnsutils tel que la commande dig.
