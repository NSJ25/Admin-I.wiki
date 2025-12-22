# Exercice 3 Troubleshooting DNS

Nom : Nsenda jeremie    
Date : Samedi 22/11/2025  

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. Lorsque l’on effectue un ping vers :


Cible | Résultat
--|--   
www.google.com | fonctionne  
1.1.1.1 | fonctionne  
www.woodytoys.lab | ne fonctionne pas

<img width="916" height="576" alt="image" src="https://github.com/user-attachments/assets/3203aedf-79d5-410b-a8e3-a85a9c32c881" />

## Collecte des symptômes

### dig

Machine : Client Linux.

Commandes :
  
  dig @192.168.0.3 www.woodytoys.lab  
  dig @192.168.0.2 www.woodytoys.lab  
  dig @192.168.0.3 4.0.168.192.in-addr.arpa PTR  
  dig @192.168.0.2 4.0.168.192.in-addr.arpa PTR

Objectif : Vérifier si le problème provient du serveur SOA ou du résolveur, et si les zones directe et inverse sont correctement configurées.

Output attendu : Réponse contenant l’adresse IP correcte pour www.woodytoys.lab.

Output obtenu :
 
<img width="814" height="511" alt="image" src="https://github.com/user-attachments/assets/61401ccd-6122-47d3-8f97-162367ea9ce8" />

<img width="1281" height="557" alt="image" src="https://github.com/user-attachments/assets/b41646eb-b77d-4600-bbf2-b18e3460906e" />


Analyse / déduction : dig vers le SOA fonctionne correctement, cela confirme que probablement notre problème ne vient pas du soa ou des fichiers de zones, ça peut être le problème de forwarding sur le resolveur.

### Wireshark

Machine : Resolveur et Soa

Objectif : comprendre ce qui se passe réellement quand on utilise dig.

Output attendu : Les requêtes DNS sont envoyées et les réponses correctes sont reçues.

Output obtenu :

<img width="1921" height="927" alt="image" src="https://github.com/user-attachments/assets/dc5e36bb-8e46-4fe1-9bc1-f98fbb59bcb5" />

Analyse / déduction : Le résolveur interroge le root server pour résoudre le domaine woodytoys.lab, ce qui veut dire qu’il ne le connaît sûrement pas. Un résolveur DNS ne contacte un root server que lorsqu’il n’a aucune information sur un TLD.

### nslookup

Machine : Client Linux.

Commande : nslookup woodytoys.lab 192.168.0.2

Objectif : vérifier si mon resolveur connaît la zone woodytoys.lab.

Réponse attendue :

Server:  192.168.0.2
Address: 192.168.0.2#53

Name:    woodytoys.lab
Address: 192.168.0.4

Output obtenu :

<img width="689" height="120" alt="Capture d&#39;écran 2025-11-25 103123" src="https://github.com/user-attachments/assets/a816dba6-507c-496a-9e23-95888521a081" />

Analyse / déduction : Le resolveur 192.168.0.2 a bien répondu (donc il est joignable et écoute le port 53). Sa réponse est NXDOMAIN, il affirme que le nom woodytoys.lab n’existe pas selon sa base de données (ou selon ce qu’il a obtenu en interrogeant en amont). Donc la zone woodytoys.lab n’est probablement pas définie sur le resolveur il renvoie NXDOMAIN localement (cas le plus probable).

## Identification et description du problème

Selon moi le problème vient la zone woodytoys.lan n'est pas définit ou mal configuré il peux y'avoir une faute d'orthographe dans le nom de la zone 

Selon moi, le problème provient du fait que la zone woodytoys.lab n’est soit pas définie, soit mal configurée sur le serveur DNS. Une erreur d’orthographe dans le nom de la zone, que ce soit dans le fichier de configuration du serveur, dans le fichier de zone, ou dans les requêtes peut également expliquer pourquoi la résolution ne fonctionne pas.

## Proposition de solution

La solution proposée consiste à ouvrir les fichiers de configuration du resolveur afin d’identifier précisément la cause du problème et de corriger ce qui empêche la résolution de la zone woodytoys.lab.

<img width="795" height="674" alt="image" src="https://github.com/user-attachments/assets/7076e1d8-aba6-4d82-83ca-66c81f21c4a7" />



Après avoir ouvert le fichier de configuration du résolveur named.conf, nous avons constaté que la zone, correspondant à woodytoys.lab, ainsi que sa zone inverse, n’avaient pas été définies. Cela explique pourquoi les résolveurs ne pouvaient pas effectuer correctement les résolutions DNS. Il ne reste donc plus qu’à définir ces zones dans la configuration, après quoi tout devrait fonctionner normalement.



<img width="711" height="635" alt="Capture d&#39;écran 2025-11-25 105354" src="https://github.com/user-attachments/assets/1d158765-f579-40f3-953f-40b44a14fc71" />

<img width="768" height="287" alt="Capture d&#39;écran 2025-11-25 105509" src="https://github.com/user-attachments/assets/70fbe56d-7868-4c89-827f-a30c0b448c78" />







