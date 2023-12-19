# Rapport de Troubleshooting

## Informations personnelles
- **Nom :** ISTAS
- **Prénom :** LOAN
- **Date :** 17/12/23
- **Classe :** 2TL2

## Introduction
Ce rapport détaille le processus de troubleshooting de différentes situations basées sur des symptômes signalés par un utilisateur sur le réseau. Chaque situation est analysée en utilisant une méthodologie structurée avec des outils spécifiques.

## Situation 1

### Symptôme
L'employé occupant le poste "Client-1" se plaint de ne plus pouvoir naviguer sur Internet depuis la dernière mise à jour du réseau.

#### _Outils utilisés_
1. **Ping**
   - Machine : Client-1
   - Description : Analyse la connectivité réseau d'un client en testant la réponse d'une adresse IP ou d'une URL donnée.
   - Analyse Personnelle : Le test a été concluant lors de l'utilisation d'une adresse IP, mais a échoué lors de l'utilisation d'une URL. Il est probable que le problème soit lié à la résolution DNS.
   - Output : 

![image](https://github.com/Y-Rowz/Admin/assets/146989128/61c71b74-c686-4318-8b68-378a152396aa)


2. **Ifconfig**
   - Machine : Client-1
   - Description : Fournit des détails sur le réseau d'un appareil, incluant l'adresse IP et l'état de la connexion.
   - Analyse Personnelle : Vérifie si le serveur DHCP attribue une IP valide à "client1".
   - Output :

![image](https://github.com/Y-Rowz/Admin/assets/146989128/5fdab238-6756-41fe-b278-89dc6db1947a)

3. **Dig**
   - Machine : Client-1
   - Description : Confirme le fonctionnement correct d'un serveur DNS en utilisant une URL spécifique.
   - Analyse Personnelle : Utilise `dig` sur "client1" avec l'IP du DNS pour confirmer la connectivité Internet et le bon fonctionnement du serveur DNS indiqué par le status"NOERROR" (ce n'est pas le cas ci-dessous).
   - Output :

![image](https://github.com/Y-Rowz/Admin/assets/146989128/64d18b6a-38b3-4278-8167-4fe531202a8c)

4. **Links**
   - Machine : Client-1
   - Description : Ouvre un site web via une URL en ligne de commande pour vérifier la connexion Internet et la conversion d'URL en adresse IP par le serveur DNS.
   - Analyse Personnelle : Confirmer la connectivité Internet de "client1" après la résolution du problème (à la fin).
   - Output :

![image](https://github.com/Y-Rowz/Admin/assets/146989128/9a36caee-fc8a-4dd4-8d5a-353434a08eed)

5. **Wireshark**
   - Machines : Client-1 et DHCP
   - Description : Une application d'analyse de paquets réseau permettant la lecture du contenu des paquets et la détection d'erreurs dans les protocoles applicatifs.
   - Analyse Personnelle : Analyse des échanges entre le serveur DHCP et "client1", mettant en évidence l'absence de l'adresse IP du serveur DNS.
   - Output :

![image](https://github.com/Y-Rowz/Admin/assets/146989128/dc155e50-7598-4659-a8d8-9719975e1212)

### Symptômes Collectés

Suite au démarrage de la simulation et des services DHCP et DNS, un essai a été effectué avec "client1".
L'usage de la commande ping avec l'IP 8.8.8.8 (`www.google.com`) visait à évaluer la connectivité Internet.
En inspectant le fichier `/etc/resolv.conf`, il a été constaté qu'aucune configuration DNS n'était présente. Ainsi, pour accéder à un DNS, il est nécessaire que le DHCP lui transmette l'IP du serveur DNS.


### Description du problème
Pour examiner la problématique du DNS, l'outil Wireshark est essentiel pour vérifier si le serveur DHCP communique correctement toutes les informations réseau nécessaires, notamment l'adresse IP du serveur DNS, lorsqu'un client sollicite une adresse IP. Cette vérification requiert le lancement d'une capture réseau via Wireshark, suivi d'une nouvelle demande d'adresse IP au serveur DHCP à l'aide de la commande `dhclient -r` puis `dhclient`. Après cette procédure, l'analyse des données capturées par Wireshark révèle une lacune : le serveur DHCP ne transmet pas les détails concernant le DNS.

### Proposition de solution
La résolution au problème du serveur DHCP ne transmettant pas l'adresse IP du serveur DNS implique une modification directe du fichier de configuration `etc/dhcp/dhcpd.conf`. En ajoutant la ligne `option domain-name-servers 192.168.0.1`, cette modification précise explicitement que l'adresse IP du serveur DNS sur le réseau est 192.168.0.1.

Suite à l'ajout de cette option, le DHCP transmet enfin l'information du serveur de noms de domaine :

![image](https://github.com/Y-Rowz/Admin/assets/146989128/6a2470e8-0d65-4f8e-9355-c8c0568e6695)

---

## Situation 2

### Symptôme
Le client signale des problèmes d'accès à un site de l'intranet de l'entreprise.

#### _Outils utilisés_
1. **Ifconfig**
2. **Ping**
3. **Dig**
4. **Links**
5. **Wireshark**
6. **Nslookup**
   - Machine : Client-1
   - Description : La commande `nslookup` sert à identifier l'adresse IP liée à une URL et vice versa. Cet outil est essentiel pour confirmer la capacité du DNS à convertir une URL en son adresse IP correspondante. Sur le client, j'ai utilisé `nslookup` pour tester la capacité du serveur DNS à localiser l'adresse IP du site www.formation.lab.
   - Analyse Personnelle : s'assurer que l'association adresse ip - URL soit correcte.
   - Output :

![image](https://github.com/Y-Rowz/Admin/assets/146989128/628f6038-fe95-48ab-a0ea-f9b6c277f1cc)

### Symptômes Collectés

Suite au lancement de la simulation et des services DHCP, DNS, et SOA, j'ai évalué la connectivité Internet de "client1" en utilisant la commande ping avec l'adresse IP de [www.google.com](http://www.google.com/). Cependant, le client a signalé des problèmes d'accès à un site intranet plutôt qu'à Internet.

Afin de confirmer cette problématique, j'ai procédé à un ping vers [www.formation.lab](http://www.formation.lab/), révélant effectivement un problème de résolution pour cette URL. Pour approfondir l'analyse, une capture Wireshark a été lancée sur le réseau, accompagnée d'un nouveau ping pour examiner les réponses du DNS. Cette démarche a mis en évidence que le DNS ne fournissait pas l'adresse IP correcte du serveur intranet, mais une adresse différente. De plus, l'utilisation de nslookup sur [www.formation.lab](http://www.formation.lab/) a confirmé que le serveur DNS ne délivrait pas l'adresse IP attendue du serveur web intranet.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/e4a523cf-6ba5-4a7a-894d-4a88e07d0f6b)

Cette situation est discernable en utilisant la commande nslookup sur [www.formation.lab](http://www.formation.lab/), qui ne parvient pas à aboutir.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/9508fde0-8bae-4c93-977d-3157adbdbc74)

### Description du problème

L'incident observé concerne un dysfonctionnement dans la résolution DNS au sein de l'intranet de l'entreprise. Initialement, le test de connectivité avec la commande `ping` sur l'adresse IP de [`www.google.com`] a confirmé le bon fonctionnement du serveur DNS pour des requêtes externes. Cependant, des complications ont émergé lorsque le client a signalé une incapacité à accéder à un site spécifique de l'intranet, [`www.formation.lab`]. Un essai de `ping` vers cette URL a révélé une défaillance de résolution, indiquant que le serveur DNS ne parvenait pas à associer correctement l'URL avec son adresse IP correspondante au sein du réseau interne.

Pour explorer davantage, une capture de trafic réseau avec Wireshark a été effectuée lors d'une tentative de résolution DNS pour [`www.formation.lab`]. L'analyse des paquets capturés a mis en lumière que le serveur DNS ne renvoyait pas l'adresse IP correcte du site intranet, mais une adresse erronée ou non attribuée. De plus, l'utilisation de la commande `nslookup` sur [`www.formation.lab`] a confirmé ce constat, soulignant que le serveur DNS ne répondait pas avec l'adresse IP attendue pour le serveur web de l'intranet. Ce comportement suggère une configuration incorrecte ou un dysfonctionnement dans le serveur DNS, entravant la résolution adéquate des noms de domaine internes.

Plus précisément, la zone formation.lab dans le resolver n'a pas été configurée pour être redirigée vers le SOA.

### Proposition de solution
Il est nécessaire d'apporter des modifications à la configuration du serveur DNS en ajoutant la zone formation.lab. Cette modification dirigera les requêtes vers le serveur SOA, permettant ainsi un traitement approprié de la demande et la restitution de la bonne adresse IP sollicitée. Le fichier à modifier est `etc/bind/named.conf`.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/c7e9b9f6-9a78-4119-a540-df9ccde698f4)

Effectuer un ping cers `www.formation.lab` fonctionne désormais.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/bd76f8d6-8ea2-44b8-9375-58c103690531)

---

## Situation 3

### Symptôme
Erreur au démarrage du serveur SOA signalant que la zone `formation.lab` n'a pas pu se démarrer correctement.

#### _Outils utilisés_
1. **Ifconfig**
2. **Ping**
3. **Dig**
4. **Links**
5. **Wireshark**
6. **Nslookup**

### Symptômes Collectés
Après le démarrage des serveurs, j'ai effectué plusieurs essais de ping sans succès. En explorant les détails du serveur SOA, j'ai remarqué qu'une erreur survenait lors du démarrage, indiquant que la zone `formation.lab` n'a pas pu être initialisé.

![image](https://github.com/Y-Rowz/Admin/assets/146989128/27347a24-713b-4264-b871-4e2fb8b9ee69)

### Description du problème
Après l'identification du problème, l'examen du fichier de zone DNS dans `etc/bind/formation.lab` a révélé des erreurs. La comparaison avec les fichiers SOA fonctionnels a mis en évidence des omissions importantes, notamment l'absence d'un point final dans le nom de domaine, essentiel pour signaler la fin du domaine dans la zone DNS. De plus, une correction a été apportée à la ligne `@ IN MX 10 mail`, devenant ainsi @ IN MX 10 mail.formation.lab. Ces ajustements ont permis un redémarrage sans incident du SOA.

### Proposition de solution
Pour remédier à la situation, les modifications suivantes ont été apportées au fichier de zone DNS :

- Ajout d'un point final au nom de domaine dans `etc/bind/formation.lab.`
- Correction de la ligne `@ IN MX 10 mail` en `@ IN MX 10 mail.formation.lab`.

Ces ajustements ont facilité un redémarrage réussi du SOA. Pour confirmer l'efficacité des corrections, un test de ping sur [`www.formation.lab`] depuis le client a été effectué pour vérifier la connexion à l'intranet. Une vérification supplémentaire a confirmé que le SOA renvoyait correctement l'adresse IP associée à l'URL [`www.formation.lab`] (= 192.168.0.4).


