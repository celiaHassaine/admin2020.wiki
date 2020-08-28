# Service DNS

## Installation:
Pour cette partie, nous avons décidé d'utiliser bind9. Son installation est assez simple. Il suffit d'entrer la commande 
> sudo apt-get bind9 dnsutils

le paquet bind9 va déjà installer tout les fichiers nécessaires pour une bonne configuration de DNS (ces fichiers se trouveront dans _/etc/bind_) et le paquet dnsutils met à disposition des outils pour tester et débugger le service DNS.
## Configuration:
Au niveau de la configuration, Nous avons d'abord défini nos zones externe et interne dans le fichier _named.conf.local_. nous avons déterminé une access list que nous avons nommé _internals_. ces deux zones se trouvent dans deux vues différentes ce qui facilite la configuration des options pour chaque zone (allow-transfer, allow-recursion etc.). Étant donné que nous utilisons un système de vue, nous devions également mettre les zones par défaut dans une vue que nous avons appelé _default_. Ces dernières se trouvent dans le fichier _named.conf.default-zones_ 

Enfin, il faut créer les fichiers de zones: un pour le réseau interne et un pour le réseau externe. Nous y ajoutons les records A nécessaires pour le service web, mail et voip.

Il est très important de restart le service après chaque changement de configuration grâce à la commande 
> sudo service bind9 restart
## Maintien:
Pour vérifier le trafic sur notre DNS, un outil bien pratique à installer s'offre à nous: dnstop. Il offre diverses tables du traffic. la simple commande
> sudo dnstop _NomInterface_

permet de surveiller le traffic sur cette interface. Evidemment, une série d'options est disponible. Par exemple, l'option -l 2 permet de conserver 2 tables: une avec des noms de domains de premier niveau et une autre avec des noms de domaine de second niveau. La liste des options est bien longue donc je vous invite à consulter la [page manuel](https://linux.die.net/man/8/dnstop) de cet outil

Pour ajouter un site, il suffit d’ajouter sa configuration dans /etc/apache2/sites-available et ensuite, dans ce fichier, exécuter la commande 
> sudo a2ensite nomDuFichier 

La suppression d’un site se fait au même endroit mais avec la commande 
> sudo a2dissite nomDuFichier. 

Ajouter une adresse IP dans les privilégiés de l’intranet, Il suffit d’ajouter l’adresse IP dans l’access list situé dans le fichier _/etc/bind/named.conf.local_.

Le certificat SSL devrait se remettre à jour automatiquement mais si cela n’est pas le cas, la commande 
> sudo certbot --apache 

crée un certificat et le met en application.

## S'assurer du bon fonctionnement:
Pour s'assurer que la configuration est bien fonctionnel, un simple ping peut indiquer si le nom de domaine pointe sur la bonne adresse ip
> ping _siteInternet_

On peut également s'en assurer grâce à la commande dig. De plus, nous pouvons essayer de ping l'intranet et voir que, contrairement aux deux autres sites, il est indisponible.
## Troubleshooting:
En cas de problèmes, tout est marqué dans les fichier logs _/var/log/syslog_ ou utiliser la commande 
> sudo service bind9 status

Nous pouvons également faire appel aux outils mis à disposition par dnsutils tel que la commande _dig_.
deux autres commandes permettent également de tester la configuration et la zone 
> sudo named-checkconf _FichierNamed.conf_

> sudo named-checkzone _NomDeLaZone_ _Fichier.db_
