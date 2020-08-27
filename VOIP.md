# Service VOIP
## DialPlan  |User|Dial|Description| | :----: | :----: | :----: | |Internet acces|contact@woodytoys.be|Woodytoys is accessible in VOIP from that address.| |Outside | 0X | Call the sip provider to do external calls with what was dial.  | |Direction| 1100 | Can join everyone inside and outside but can only be joined via the secretaire. | |Secretariat| 1200 | Can join and be joined by everyone inside the company. It's also the only one that can be called from outside. | |Comptability| 1300 1301 1302 | Can join everyone inside (except for the director) and outside. 1300 is for the comptability service, the other two are personnals dial for each comptable. When someone dial 1300 he'll be redirected to the first disponible comptable. | |Workers| 1400 1450 | Can join everyone inside (except for the director) but no one outside. 1400 for the atelier and 1450 for the hangar.| |Commercial| 1500 1501 1502 | Can join everyone inside (except for the director) and outside. 1500 is for the commercials

## Installation:
@TODO commandes de type "Git clone" ou "Docker run", vraiment expliquer comment le lancer 
## Configuration:
@TODO expliquer comment le configurer
## Maintien:
@TODO Expliquer comment le maintenir (ajout d'utilisteur, etc)
## S'assurer du bon fonctionnement:
@TODO Procédure de validation de monitoring, repris du rapport technique
## Troubleshooting:
@TODO Ou trouver l'information de troubleshhosting en cas de probleme (logs, etc)