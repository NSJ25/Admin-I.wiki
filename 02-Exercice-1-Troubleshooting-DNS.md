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
  dig @192.168.0.2 www.google.com A

Objectif : Voir si le problème vient du resolveur ou soa, mais aussi voir si les zones sont bien configurées.

Output attendu : Réponse contenant l’adresse IP correcte et le bon nom de domaine.

Output obtenu : 

<img width="818" height="504" alt="Capture d&#39;écran 2025-11-22 131819" src="https://github.com/user-attachments/assets/1213e091-972b-403a-9437-46719d7e92b5" />

<img width="909" height="510" alt="image" src="https://github.com/user-attachments/assets/f4eaedc9-2918-4748-86fa-bec4bc99939b" />

<img width="785" height="428" alt="Capture d&#39;écran 2025-11-22 163442" src="https://github.com/user-attachments/assets/360ba2af-ee49-4634-adb1-82fbe489fa9b" />

Analyse / déduction : dig vers le SOA fonctionne correctement, cela confirme que probablement notre problème ne vient pas du soa et des fichiers de zone, ça peut être le problème de forwarding ou cache sur le resolveur.  
Le message : récursion requested but not available, veut dire que le client veut de la récursion, mais le serveur ne fait PAS de récursion, la cause peut être:
* La récursion est désactivée
* La politique d’accès n’autorise pas le client à utiliser la récursion : liste allow-recursion { … };
* Les requêtes DNS ne sont pas autorisées depuis le client : liste allow-query { … }; trop restrictive.
* Aucun serveur de renvoi (forwarder) n’est défini
* Les forwarders configurés sont injoignables
* Le serveur DNS n’écoute pas sur la bonne interface réseau

Pour être je vais voir dans le fichier de configuration named.conf 

<img width="539" height="143" alt="image" src="https://github.com/user-attachments/assets/fbebc47f-9842-451c-9df3-8cf9334ffc56" />


## Identification et description du problème

Le problème de récursion sur le résolveur provient de la directive allow-recursion. Actuellement, elle autorise le réseau 192.168.1.0/24, alors que le réseau réel des clients est 192.168.0.0/24. En conséquence, les machines du réseau correct ne peuvent pas effectuer de requêtes récursives.

Proposition de solution

Afin de résoudre ce problème, le fichier de configuration du résolveur sera modifié pour indiquer le réseau correct dans la directive allow-recursion.

<img width="528" height="89" alt="image" src="https://github.com/user-attachments/assets/a202e7ae-790d-43b8-bfd2-c4266761584d" />

<img width="926" height="512" alt="image" src="https://github.com/user-attachments/assets/f423c901-70be-4de6-9017-ec407b475a64" />


