# Exercice 2 Troubleshooting DNS

Nom : Nsenda jeremie   
Date : Samedi 22/11/2025

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. Lorsque l’on effectue un ping vers :


Cible | Résultat
--|--   
www.google.com | fonctionne  
1.1.1.1 | fonctionne  
www.woodytoys.lab | ne fonctionne pas

<img width="815" height="464" alt="image" src="https://github.com/user-attachments/assets/30d20744-30d8-485d-a22d-5819a8a4f2e2" />

## Collecte des symptômes

Afin de résoudre le problème qui dérange notre réseau, je compte utiliser les outils et commandes ci-dessous :

### netstat -nlput | grep named 

Machine: Resolver et SOA.

Objectif : Vérifier que le service DNS (named) écoute bien sur le port 53 en TCP et UDP.

Output attendu :

  udp  0  0 0.0.0.0:53  0.0.0.0:*  PID/named  
  tcp  0  0 0.0.0.0:53  0.0.0.0:*  PID/named

Output obtenu : 
<img width="913" height="358" alt="image" src="https://github.com/user-attachments/assets/d580a05f-2147-480b-95e4-ae008ed9e948" />

<img width="770" height="397" alt="image" src="https://github.com/user-attachments/assets/0e0141cd-601c-45bf-8b70-c47ffa6521c0" />



Analyse / déduction :


### dig

Machine : Client Linux.

Commandes :
  
  dig @192.168.0.3 www.woodytoys.lab  
  dig @192.168.0.2 www.woodytoys.lab
 


Objectif : Vérifier si le problème provient du serveur SOA ou du résolveur, et si les zones directe et inverse sont correctement configurées.

Output attendu : Réponse contenant l’adresse IP correcte pour www.woodytoys.lab et le nom correct pour la zone inverse.

Output obtenu : 
<img width="1284" height="497" alt="image" src="https://github.com/user-attachments/assets/198232e8-36c1-4433-8e94-b19b582179c3" />

<img width="788" height="438" alt="Capture d&#39;écran 2025-11-24 183031" src="https://github.com/user-attachments/assets/a4c76cea-eff1-423d-bc00-bfd1049e52db" />

### Sur 192.168.0.3

Erreur : connection refused

Cela signifie que BIND n’écoute pas sur l’IP 192.168.0.3, seulement sur 127.0.0.1 (localhost) probablement.

Donc aucun client extérieur ne peut interroger ce serveur pour le moment.

### Sur 192.168.0.2

Réponse reçue, donc BIND tourne.

Analyse / déduction : 192.168.0.3 (SOA) : Erreur connection refused, BIND n’écoute que sur 127.0.0.1 (localhost). Conséquence : aucun client extérieur ne peut interroger ce serveur pour le moment.

### Wireshark

Machine utilisée :  

Output attendu : Les requêtes DNS sont envoyées et les réponses correctes sont reçues.  

Output obtenu : 
<img width="1916" height="915" alt="image" src="https://github.com/user-attachments/assets/4b5c41c4-0bbe-4dcf-b14d-b1ff63196e90" />

Analyse / déduction : Le serveur local (192.168.0.3) n’écoute pas sur l’IP réseau, uniquement sur 127.0.0.1. Toute requête venant de l’extérieur échoue (réseau unreachable / connection refused).

# Identification et description du problème

En ouvrant le fichier de configuration du résolveur, dans la directive listen-on, l’adresse IP du résolveur n’était pas présente.

BIND sur le résolveur n’écoutait que sur localhost (127.0.0.1) et donc ne recevait pas les requêtes des autres machines du réseau.

Cela explique pourquoi toutes les requêtes externes échouaient (connection refused) et pourquoi les zones n’étaient pas résolues correctement.

# Proposition de solution

Dans le fichier de configuration du résolveur (named.conf) : listen-on { 127.0.0.1; 192.168.0.2; };

<img width="425" height="53" alt="image" src="https://github.com/user-attachments/assets/dcca0773-a616-417c-af06-c26a15ee344e" />

<img width="731" height="332" alt="Capture d&#39;écran 2025-11-24 190635" src="https://github.com/user-attachments/assets/8f6766ff-acbc-48df-a0ac-845462ed3e2b" />
