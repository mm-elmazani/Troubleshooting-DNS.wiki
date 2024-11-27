# TROUBLESHOOTING 1

## Identification du problème


Les pings vers **www.google.com** et www.woodytoys.lab échouaient sur les deux postes de travail (direction et atelier), avec l'erreur **_"Temporary failure in name resolution"_**.

![ping echouait](https://github.com/user-attachments/assets/820b472b-01d5-45a3-8dac-4c937b936953)



## Collecte des symptômes

J’ai d’abord vérifié si tous les processus sont activés dans les serveurs du **DHCPD**, du **Resolveur** et du **SOA** après, j'ai utilisé `dig www.google.com` depuis le poste de **direction**, j’ai observé l'avertissement `"recursion requested but not available"`, ce qui indique un problème de configuration du serveur **DNS**, notamment sur **la gestion de la récursivité**.

![test de dig google depui director](https://github.com/user-attachments/assets/bfefc10b-9a47-4cf3-a12f-c9a3c4177f1e)



## Description du problème 
 
L'erreur se trouve dans la configuration du serveur **DNS**, plus précisément dans le fichier `named.conf`. Le problème est lié à la mauvaise configuration de l'option `allow-recursion`, où le réseau autorisé pour la récursivité était défini comme `192.168.1.0`, alors que le réseau correct était `192.168.0.0`.

![identification du problème --- muavais réseaux dans allow-recursion](https://github.com/user-attachments/assets/6fb123ca-35cf-4294-ab26-2cdb24350215)


Le symptôme observé était l'échec des pings vers **www.google.com** et **www.woodytoys.lab** avec l'erreur `"Temporary failure in name resolution"`.
L'avertissement retourné par la commande `dig` (`"recursion requested but not available"`) a permis d'identifier le problème de configuration **DNS**. Cet avertissement indique que le serveur **DNS** ne permettait pas de résoudre de manière récursive les requêtes externes (comme celle vers **www.google.com**) à cause de la mauvaise configuration du réseau dans `allow-recursion.`



## Proposition de solution 

Pour résoudre ce problème, il faut corriger la configuration du **Resolver** dans le fichier `named.conf` en modifiant l'option `allow-recursion`. Le réseau spécifié dans cette option doit correspondre à l'adresse du réseau correct, ici 192.168.0.0 au lieu de 192.168.1.0. Une fois cette modification effectuée, il faut redémarrer le service DNS pour appliquer les changements.

Après avoir corrigé la configuration et redémarré le service DNS, on peut tester à nouveau les pings (`ping www.google.com `et `ping www.woodytoys.lab` ) depuis les postes de travail pour vérifier la connectivité.


![ping depuis atelier apres correction du problème](https://github.com/user-attachments/assets/6e86f5cd-cc0a-4765-9677-7efd1004ae1d)

![apres avoir ajouter la bonne ip dans la conf du resolveur, les ping fonctionnent](https://github.com/user-attachments/assets/7ffa37f0-9134-4076-acae-37020ef470f2)
