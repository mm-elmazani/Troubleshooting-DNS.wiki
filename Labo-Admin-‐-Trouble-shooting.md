Nom : El Mazani
Prénom : Mohamed Mokhtar
date : 27/11/2024
classe : 2TM1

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

Pour résoudre ce problème, il faut corriger la configuration du **Resolver** dans le fichier `named.conf` en modifiant l'option `allow-recursion`. Le réseau spécifié dans cette option doit correspondre à l'adresse du réseau correct, ici 192.168.0.0 au lieu de 192.168.1.0. Une fois cette modification effectuée, il faut redémarrer (grâce à `ps -A` pour identifier **le processus ID**, puis `kill le PID` et lancer le processus) le service **DNS** pour appliquer les changements.

Après avoir corrigé la configuration et redémarré le service **DNS**, on peut tester à nouveau les pings (`ping www.google.com `et `ping www.woodytoys.lab` ) depuis les postes de travail pour vérifier la connectivité.


![ping depuis atelier apres correction du problème](https://github.com/user-attachments/assets/6e86f5cd-cc0a-4765-9677-7efd1004ae1d)

![apres avoir ajouter la bonne ip dans la conf du resolveur, les ping fonctionnent](https://github.com/user-attachments/assets/7ffa37f0-9134-4076-acae-37020ef470f2)

# TROUBLESHOOTING 2

## Identification du problème

1. Le ping vers **www.google.com** fonctionne : Cela signifie que la résolution **DNS** et la connectivité Internet sont correctes pour **les domaines externes**.

2. Le ping vers **www.woodytoys.lab** ne fonctionne pas, `erreur : "Name or service not known"` : Cette erreur indique que le serveur **DNS** ne parvient pas à résoudre le **domaine interne** **www.woodytoys.lab**. Cela signifie probablement un problème de configuration sur le serveur **DNS**, empêchant la résolution correcte des noms internes.


![ping raté pour woodytoys lab ](https://github.com/user-attachments/assets/497701e3-f5fe-4313-a45c-e14d567ce258)


![resultat du ping de woodytoys lab sur Wireshark](https://github.com/user-attachments/assets/9fe40f40-49fa-4fef-8d0d-f765c516e0c5)




## Collecte des symptômes

Dans le cadre du diagnostic du problème de résolution **DNS**, plusieurs outils ont été utilisés pour analyser la situation.

Tout d'abord, **Wireshark** a été utilisé sur le poste de travail direction pour capturer le trafic **DNS** et observer les requêtes et réponses. L'analyse du message **DNS** retourné dans **Wireshark** a révélé la ligne suivante : `"Standart query response 0x1018 No such name PTR 4.0.168.192.in-addr.arpa SOA ..."`. Ce message suggère qu'il y a un problème avec la résolution inversée ou un nom de domaine mal configuré pour l'adresse IP demandée. En l'occurrence, il indiquait que le serveur **DNS** ne parvenait pas à trouver l'enregistrement pour le domaine **www.woodytoys.lab**.

Ensuite, un `**ping**` a été effectué sur le domaine **www.woodytoys.lab** depuis le même poste de travail. Le résultat obtenu, `"Name or service not known"`, a confirmé qu'il y avait bien un problème de résolution **DNS** pour ce domaine, ce qui rendait impossible l'accès au service.

Enfin, un test avec `**dig**` a été effectué sur le même poste de travail pour essayer de résoudre le domaine **www.woodytoys.lab**. Le retour de la commande ne fournissait pas de réponse satisfaisante et indiquait plutôt une réponse incorrecte, ce qui a confirmé qu'il y avait un problème dans la configuration du serveur **DNS**, empêchant la résolution correcte du domaine interne.

Ces observations ont permis de cibler la source du problème et de commencer à chercher la solution dans la configuration du serveur DNS.



## Description du problème 

L'erreur se situe dans la configuration du serveur DNS. Plus précisément, le paramètre `listen-on` dans le fichier de configuration du SOA (serveur DNS) était incorrect. Il était configuré pour écouter uniquement sur 127.0.0.1 (localhost), ce qui empêche le serveur de répondre aux requêtes provenant des autres machines sur le réseau.

Le message `"Name or service not known"` et les observations dans **Wireshark** et `dig` montrent que le serveur **DNS** n'est pas capable de résoudre le domaine **woodytoys.lab**. Cela est dû à la mauvaise configuration de l'interface d'écoute du serveur **DNS**, qui ne permet pas aux machines sur le réseau d'interroger le serveur.


## Proposition de solution 

Il faut corriger la configuration du serveur **DNS** en modifiant le paramètre `listen-on` dans le fichier de configuration du **SOA**. Le paramètre `listen-on` doit être configuré pour écouter sur le réseau interne, par exemple `192.168.0.0` mais j’ai préféré configurer `listen-on` en `any`, pour qu’il puisse écouter sur toutes les interfaces, en modifiant la ligne suivante dans le fichier de configuration **`named.conf`** : `listen-on { any; };`




# TROUBLESHOOTING 3

## Identification du problème

1.	Le `ping` vers **www.google.com** fonctionne : Cela montre que la connectivité **Internet** fonctionne correctement.

2.	Le `ping` vers **www.woodytoys.lab** échoue, `erreur : "Name or service not known"` : Cela signifie que le serveur **DNS** ne parvient pas à résoudre le domaine **www.woodytoys.lab**. Le problème semble être lié à une mauvaise configuration du serveur **DNS**, empêchant la résolution correcte de ce domaine.

![ping vers woodytoys lab fonctionne pas](https://github.com/user-attachments/assets/fd384f0c-32da-427d-a5ed-d026e777db8a)



## Collecte des symptômes
Tout d'abord, un test de `ping` a été effectué depuis le poste de travail direction vers le domaine www.woodytoys.lab. Le message d'erreur `"Name or service not known"` a clairement indiqué qu'il y avait un échec dans la résolution **DNS** pour ce domaine, confirmant que le serveur DNS ne parvenait pas à résoudre le nom interne. 

Ensuite, **Wireshark** a été lancé sur le poste de travail direction afin de capturer le trafic **DNS** et observer les requêtes et réponses. L'analyse des données retournées a révélé un message indiquant : `"Standart query response 0x1018 No such name PTR 4.0.168.192.in-addr.arpa SOA..."`. Ce message suggère qu'il y a un problème de résolution du nom **www.woodytoys.lab**, probablement lié à l'absence d'enregistrement pour ce domaine dans la configuration **DNS**.

Enfin, un test avec `dig` a également été réalisé sur le poste de travail direction pour interroger le domaine **www.woodytoys.lab**. La réponse retournée par la commande était `"status: NXDOMAIN"`, ce qui signifie que le serveur **DNS** ne connaît pas ce nom de domaine. Ce message pointe vers un problème dans la configuration du serveur **DNS**, sûrement lié à des zones DNS non définies ou mal configurées pour ce domaine.

![le dig du woodytoys lab](https://github.com/user-attachments/assets/e95632a8-1f25-4824-aa90-640953c044a5)

Ces résultats ont permis de cerner le problème, en indiquant que la configuration des zones **DNS** était peut-être incomplète ou incorrecte.

## Description du problème 

L'erreur se situe dans la configuration du fichier `named.conf` du serveur **DNS** (résolveur). Il manquait les configurations des zones **DNS** pour `woodytoys.lab` et `0.168.192.in-addr.arpa`, ce qui empêchait la résolution correcte des noms pour ces domaines.

Les symptômes (`ping` échoué avec `"Name or service not known"` et réponse `"NXDOMAIN"` de `dig`) montrent que le serveur **Resolveur **ne connaît pas les zones **DNS** nécessaires pour résoudre les noms internes. L'absence des configurations de zone dans `named.conf` empêche la résolution du domaine **www.woodytoys.lab**.


## Proposition de solution 

Il faut ajouter la configuration des zones manquantes dans le fichier named.conf du résolveur, comme suit :

![ajout des zone pour rgler le problème](https://github.com/user-attachments/assets/bde03833-2a1d-45fc-8bd0-6fe867b0a1b2)

Après avoir ajouté les zones dans named.conf et redémarré les services, j’ai executé les commandes `ping www.woodytoys.lab` et `dig www.woodytoys.lab` sur les deux postes (**direction** et **atelier**) et les commandes se sont bien exécuter

![RESOLUE preuve que les pings ur les deux poste fonctionne ](https://github.com/user-attachments/assets/bf586d7f-4565-45c3-b555-987100727df5)

![RESOLUE preuve que les dig fonctione sur les deux postes](https://github.com/user-attachments/assets/69767278-9047-4da5-a273-741fd2053202)
