# Exercice 2 Troubleshooting DNS

Nom : Nsenda jeremie 
Date : Samedi 22/11/2025

## Bug Report
Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise.  A vous d'analyser la situation, de collecter les symptômes pour comprendre le problème puis de corriger les configurations.




# Exercice 1 Troubleshooting DNS

Nom : Nsenda Jérémie  
Date : Samedi 22/11/2025

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. Quand j'essaie de faire un ping vers un nom de domaine, cela ne fonctionne pas, le ping ne fonctionne qu'avec des adresses IP.
 
<img width="784" height="269" alt="Capture d&#39;écran 2025-11-22 121905" src="https://github.com/user-attachments/assets/92abbbbb-28ec-44d9-b354-7570c1cb58f0" />

## Collecte des symptômes

Afin de résoudre le problème qui dérange notre réseau, je compte utiliser les outils et commandes ci-dessous :

### netstat -nlput | grep named 

Machine: Resolver et SOA.

Objectif : Vérifier que le service DNS (named) écoute bien sur le port 53 en TCP et UDP.

Output attendu :

  udp  0  0 0.0.0.0:53  0.0.0.0:*  PID/named  
  tcp  0  0 0.0.0.0:53  0.0.0.0:*  PID/named

Output obtenu : 

<img width="914" height="548" alt="Capture d&#39;écran 2025-11-22 125528" src="https://github.com/user-attachments/assets/7fa17e2b-2c68-4ef7-b6b2-b68ad2c223b5" />

Analyse / déduction :

### dig

Machine : Client Linux.

Commandes :
  
  dig @192.168.0.3 www.woodytoys.lab  
  dig @192.168.0.3 4.0.168.192.in-addr.arpa PTR  
  dig @192.168.0.X www.google.com A

Objectif : Voir si le problème vient du resolveur ou soa, mais aussi voir si les zones sont bien configurées.

Output attendu : Réponse contenant l’adresse IP correcte et le bon nom de domaine.

Output obtenu : 

<img width="818" height="504" alt="Capture d&#39;écran 2025-11-22 131819" src="https://github.com/user-attachments/assets/1213e091-972b-403a-9437-46719d7e92b5" />

<img width="909" height="510" alt="image" src="https://github.com/user-attachments/assets/f4eaedc9-2918-4748-86fa-bec4bc99939b" />

Analyse / déduction : dig vers le SOA fonctionne correctement, cela confirme que probablement notre problème ne vient pas du soa et des fichiers de zone, ça peut être le problème de forwarding ou cache sur le resolver. Le resolver ne fait pas le recursion 

### Wireshark

Machine utilisée : resolver  

Output attendu : Les requêtes DNS sont envoyées et les réponses correctes sont reçues.  

Output obtenu : 

<img width="1921" height="1026" alt="image" src="https://github.com/user-attachments/assets/47d67555-1455-4d6e-84df-9aa512a8b5bc" />

Analyse / déduction :