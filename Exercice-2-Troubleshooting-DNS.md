# Exercice 2 Troubleshooting DNS

Nom : Nsenda jeremie   
Date : Samedi 22/11/2025

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. Lorsque l’on effectue un ping vers :

www.google.com → fonctionne

1.1.1.1 → fonctionne

www.woodytoys.lab → ne fonctionne pas

<img width="815" height="464" alt="image" src="https://github.com/user-attachments/assets/30d20744-30d8-485d-a22d-5819a8a4f2e2" />

## Collecte des symptômes

Afin de résoudre le problème qui dérange notre réseau, je compte utiliser les outils et commandes ci-dessous :

### dig

Machine : Client Linux.

Commandes :
  
  dig @192.168.0.3 www.woodytoys.lab  
  dig @192.168.0.3 4.0.168.192.in-addr.arpa PTR  
  dig @192.168.0.2 www.woodytoys.lab
  dig @192.168.0.2 4.0.168.192.in-addr.arpa PTR

Objectif : Voir si le problème vient du resolveur ou soa, mais aussi voir si les zones sont bien configurées.

Output attendu : Réponse contenant l’adresse IP correcte et le bon nom de domaine.

Output obtenu : 



Analyse / déduction : dig vers le SOA fonctionne correctement, cela confirme que probablement notre problème ne vient pas du soa et des fichiers de zone, ça peut être le problème de forwarding ou cache sur le resolver. Le resolver ne fait pas le recursion 

### Wireshark

Machine utilisée : resolver  

Output attendu : Les requêtes DNS sont envoyées et les réponses correctes sont reçues.  

Output obtenu : 



Analyse / déduction :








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