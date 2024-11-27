# TROUBLESHOOTING 1

***

## Identification du problème

***

 
Les pings vers www.google.com et www.woodytoys.lab échouaient sur les deux postes de travail (direction et atelier), avec l'erreur "Temporary failure in name resolution".
Collecte des symptômes
Quels outils d'investigation sont intéressants dans cette situation ? Pour chacun d'eux : 
•	Nommez-le
•	Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres 
•	Donnez un screenshot de l'output obtenu 
•	Indiquez ce que vous déduisez de cet output
Liste des outils : Wireshark, ping, traceroute, ip a, dig/nslookup, netstat, affichage de fichiers systèmes, affichage de logs, nmap, ... 
J’ai d’abord vérifier si tout les processus sont activé dans les serveur du DHCPD, du Resolveur et du SOA après j’ai utilisé dig www.google.com depuis le poste de direction, j’ai observé l'avertissement "recursion requested but not available", ce qui indique un problème de configuration du serveur DNS, notamment sur la gestion de la récursivité.


Description du problème 
•	Où se trouve l'erreur?   
L'erreur se trouve dans la configuration du serveur DNS, plus précisément dans le fichier named.conf. Le problème est lié à la mauvaise configuration de l'option allow-recursion, où le réseau autorisé pour la récursivité était défini comme 192.168.1.0, alors que le réseau correct était 192.168.0.0.


•	Quel est le lien entre les symptômes et cette erreur? 

Le symptôme observé était l'échec des pings vers www.google.com et www.woodytoys.lab avec l'erreur "Temporary failure in name resolution".

L'avertissement retourné par la commande dig ("recursion requested but not available") a permis d'identifier le problème de configuration DNS. Cet avertissement indique que le serveur DNS ne permettait pas de résoudre de manière récursive les requêtes externes (comme celle vers www.google.com) à cause de la mauvaise configuration du réseau dans allow-recursion.





Proposition de solution 
•	Que faire pour régler le problème?
Pour résoudre ce problème, il faut corriger la configuration du serveur DNS dans le fichier named.conf en modifiant l'option allow-recursion. Le réseau spécifié dans cette option doit correspondre à l'adresse du réseau correct, ici 192.168.0.0 au lieu de 192.168.1.0. Une fois cette modification effectuée, il faut redémarrer le service DNS pour appliquer les changements.
•	Comment valider que le problème est effectivement résolu? Donnez les commandes à utiliser et prouver que le bug est résolu en montrant l'output obtenu. 
Après avoir corrigé la configuration et redémarré le service DNS, on peut tester à nouveau les pings (ping [www.google.com](http://www.google.com/)  et ping [www.woodytoys.lab](http://www.woodytoys.lab/) ) depuis les postes de travail pour vérifier la connectivité.