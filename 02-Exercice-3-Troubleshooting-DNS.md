# Exercice 3 Troubleshooting DNS

Nom : Nsenda jeremie    
Date : Samedi 22/11/2025     
Usage des IAGs : Oui uniquement pour la correction d'orthographe. 

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d’accès aux services de l’entreprise.
Lorsque l’on effectue un ping vers certains services internes, la résolution de nom ne fonctionne pas correctement.

## Collecte des symptômes

### Outil 1 : `ip a`

Machine : client direction

Objectif : vérifier que le client dispose bien d’une adresse IP valide.

Résultat obtenu :       
<img width="1078" height="273" alt="image" src="https://github.com/user-attachments/assets/57c2e4b5-a78a-4493-a459-2e736c4f7312" />
            
Le client possède l’adresse IP 192.168.0.10

### Outil 2 : `ping`

Machine : client direction

Commande : `ping` 

Résultat attendu : Réponses ICMP provenant des serveurs.

Résultat obtenu :               
<img width="916" height="576" alt="image" src="https://github.com/user-attachments/assets/3203aedf-79d5-410b-a8e3-a85a9c32c881" />

Cible | Résultat
--|--   
www.google.com | fonctionne  
1.1.1.1 | fonctionne  
www.woodytoys.lab | ne fonctionne pas

### Outil 3 : `netstat -nltup`

Machine : serveurs soa & resolver

Résultat attendu : bind écoute sur le port 53

Résultat obtenu :   
<img width="977" height="383" alt="image" src="https://github.com/user-attachments/assets/c4de6fc6-fb1f-408a-9a2b-ccabd9a5d2ed" />
La machine resolver écoute sur le port 53

<img width="988" height="381" alt="image" src="https://github.com/user-attachments/assets/cdd03a7f-0238-4ae1-a487-09f15f781a08" />
La machine SOA écoute sur le port 53

### Outil 4 : `dig`

Machine : Client direction.

Commandes :
  
  dig @192.168.0.3 www.woodytoys.lab  
  dig @192.168.0.2 www.woodytoys.lab  
  dig @192.168.0.3 4.0.168.192.in-addr.arpa PTR  
  dig @192.168.0.2 4.0.168.192.in-addr.arpa PTR

Objectif : Vérifier si le problème provient du serveur SOA ou du résolveur, et si les zones directe et inverse sont correctement configurées.

Output attendu : Réponse contenant l’adresse IP correcte pour www.woodytoys.lab.

Output obtenu :

<img width="899" height="527" alt="image" src="https://github.com/user-attachments/assets/acb3d5dd-362e-4939-afd1-f2a179141b9b" />
Le SOA répond correctement lorsqu’on lui demande l’adresse IP de www.woodytoys.lab.

<img width="914" height="534" alt="image" src="https://github.com/user-attachments/assets/8a21b6e5-6aa7-4e1d-a3e6-a73ba0277fac" />
Le SOA répond correctement lorsqu’on lui demande le nom associé à l’adresse IP 192.168.0.4.

<img width="1280" height="495" alt="image" src="https://github.com/user-attachments/assets/35c1921f-24e9-4239-8a80-45362954ee56" />
Le resolver ne répond pas correctement lorsqu’on lui demande l’adresse IP de www.woodytoys.lab et interroge le serveur root au lieu du SOA.

<img width="1037" height="500" alt="image" src="https://github.com/user-attachments/assets/c4ebf801-b735-425d-bac8-3420f0465912" />
Le resolver ne répond pas correctement lorsqu’on lui demande la résolution inverse et interroge également le serveur root.

Analyse / déduction :  
Les requêtes dig envoyées directement vers le SOA fonctionnent correctement. Cela confirme que le problème ne provient pas du serveur SOA ni des fichiers de zone. Le problème semble venir de la configuration du forwarding ou de la connaissance de la zone sur le resolver.

### Outil  : `Wireshark`

Machine : serveurs resolver & soa

Objectif : Comprendre ce qui se passe réellement lors de l’utilisation de dig.

Output attendu : Les requêtes DNS sont envoyées et les réponses correctes sont reçues.

Observation :   
<img width="960" height="813" alt="Capture d&#39;écran 2026-01-10 131106" src="https://github.com/user-attachments/assets/87a29642-8410-43ec-84b2-3a1ff3423bc9" />
Le SOA répond correctement aux requêtes.


<img width="1062" height="933" alt="Capture d&#39;écran 2026-01-10 131705" src="https://github.com/user-attachments/assets/f4fa44ad-0772-4e08-bc4d-277f0a1dc606" />
Le resolver interroge les serveurs root au lieu du SOA.

Analyse / déduction :
Le résolveur interroge les serveurs root pour résoudre le domaine woodytoys.lab, ce qui signifie qu’il ne connaît pas cette zone. Un résolveur DNS ne contacte un serveur root que lorsqu’il ne possède aucune information sur le domaine demandé.

### Outil 5 : `nslookup` 

Machine : Client direction.

Commande : nslookup woodytoys.lab 192.168.0.2

Objectif : vérifier si mon resolver connaît la zone woodytoys.lab.

Réponse attendue :

Server:  192.168.0.2
Address: 192.168.0.2#53

Name:    woodytoys.lab
Address: 192.168.0.4

Output obtenu :

<img width="689" height="120" alt="Capture d&#39;écran 2025-11-25 103123" src="https://github.com/user-attachments/assets/a816dba6-507c-496a-9e23-95888521a081" />

Analyse / déduction :
Le resolver 192.168.0.2 répond bien, ce qui prouve qu’il est joignable et écoute sur le port 53. Cependant, il retourne une réponse NXDOMAIN, indiquant que le nom woodytoys.lab n’existe pas selon sa configuration. Cela confirme que la zone n’est pas définie localement sur le resolver.

## Identification et description du problème

Selon moi, le problème provient du fait que la zone woodytoys.lab n’est soit pas définie, soit mal configurée sur le serveur resolver. Une erreur d’orthographe dans le nom de la zone, que ce soit dans le fichier de configuration du serveur, dans le fichier de zone, ou dans les requêtes peut également expliquer pourquoi la résolution ne fonctionne pas.

## Proposition de solution

La solution proposée consiste à ouvrir les fichiers de configuration du resolver afin d’identifier précisément la cause du problème et de corriger ce qui empêche la résolution de la zone woodytoys.lab.

<img width="795" height="674" alt="image" src="https://github.com/user-attachments/assets/7076e1d8-aba6-4d82-83ca-66c81f21c4a7" />

Après avoir ouvert le fichier de configuration du résolveur named.conf, nous avons constaté que la zone, correspondant à woodytoys.lab, ainsi que sa zone inverse, n’avaient pas été définies. Cela explique pourquoi le resolver ne pouvaient pas effectuer correctement la résolution DNS. Il ne reste donc plus qu’à définir ces zones dans la configuration, après quoi tout devrait fonctionner normalement.

<img width="711" height="635" alt="Capture d&#39;écran 2025-11-25 105354" src="https://github.com/user-attachments/assets/1d158765-f579-40f3-953f-40b44a14fc71" />

<img width="768" height="287" alt="Capture d&#39;écran 2025-11-25 105509" src="https://github.com/user-attachments/assets/70fbe56d-7868-4c89-827f-a30c0b448c78" />

