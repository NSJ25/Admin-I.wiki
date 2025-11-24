# Exercice 2 Troubleshooting DNS

Nom : Nsenda jeremie   
Date : Samedi 22/11/2025

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. Lorsque l’on effectue un ping vers :


Cible | Résultat
-- | --
www.google.com | ✅ fonctionne
1.1.1.1 | ✅ fonctionne
www.woodytoys.lab | ❌ ne fonctionne pas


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
<img width="1284" height="497" alt="image" src="https://github.com/user-attachments/assets/198232e8-36c1-4433-8e94-b19b582179c3" />

<img width="788" height="438" alt="Capture d&#39;écran 2025-11-24 183031" src="https://github.com/user-attachments/assets/a4c76cea-eff1-423d-bc00-bfd1049e52db" />

Sur 192.168.0.3

Erreur : connection refused

Cela signifie que BIND n’écoute pas sur l’IP 192.168.0.3, seulement sur 127.0.0.1 (localhost) probablement.

Donc aucun client extérieur ne peut interroger ce serveur pour le moment.

2️⃣ Sur 192.168.0.2

Réponse reçue, donc BIND tourne.

status: NXDOMAIN → la zone woodytoys.lab n’est pas définie sur ce serveur.

L’autorité renvoyée est la racine (.) → normal quand la zone n’existe pas.

🔹 Conclusions

192.168.0.3 : BIND ne sert à rien tant qu’il n’écoute pas sur l’IP réseau.

192.168.0.2 : BIND fonctionne mais la zone woodytoys.lab n’est pas déclarée.


Analyse / déduction : dig vers le SOA fonctionne correctement, cela confirme que probablement notre problème ne vient pas du soa et des fichiers de zone, ça peut être le problème de forwarding ou cache sur le resolver. Le resolver ne fait pas le recursion 



### Wireshark

Machine utilisée : resolver  

Output attendu : Les requêtes DNS sont envoyées et les réponses correctes sont reçues.  

Output obtenu : 
<img width="1916" height="915" alt="image" src="https://github.com/user-attachments/assets/4b5c41c4-0bbe-4dcf-b14d-b1ff63196e90" />




Analyse / déduction :


Le serveur local (192.168.0.3) n’écoute pas sur l’IP réseau, uniquement sur localhost (127.0.0.1).

Donc toute requête venant de l’extérieur → connection refused → réseau unreachable.

Les SOA apparaissent dans les réponses car :

Quand un résolveur récursif ne trouve pas une zone, il renvoie l’enregistrement SOA de la zone autoritaire (ici racine .) pour dire : « je suis autoritaire pour cette zone et je n’ai rien pour ton domaine ».

Les résolveurs ne peuvent pas joindre ton serveur, donc ils essayent de se baser sur leur cache ou sur les serveurs supérieurs, mais sans succès si le domaine n’est pas publié publiquement.





Voici une version corrigée et clarifiée de ton analyse, en markdown, avec quelques précisions techniques :

## Analyse des tests DNS avec `dig` et Wireshark

### 1️⃣ Tests `dig`

**Machine utilisée :** Client Linux  
**Commandes testées :**

```bash
dig @192.168.0.3 www.woodytoys.lab  
dig @192.168.0.3 4.0.168.192.in-addr.arpa PTR  
dig @192.168.0.2 www.woodytoys.lab
dig @192.168.0.2 4.0.168.192.in-addr.arpa PTR


Objectif :
Vérifier si le problème provient du serveur SOA ou du résolveur, et si les zones directe et inverse sont correctement configurées.

Output attendu :
Réponse contenant l’adresse IP correcte pour www.woodytoys.lab et le nom correct pour la zone inverse.

Output obtenu :

Sur 192.168.0.3 :

;; communications error ... connection refused


Sur 192.168.0.2 :

status: NXDOMAIN
AUTHORITY SECTION: .


Analyse :

192.168.0.3 (SOA) :

Erreur connection refused → BIND n’écoute que sur 127.0.0.1 (localhost).

Conséquence : aucun client extérieur ne peut interroger ce serveur pour le moment.

192.168.0.2 (résolveur) :

BIND fonctionne, mais NXDOMAIN → la zone woodytoys.lab n’est pas déclarée sur ce serveur.

L’autorité renvoyée est la racine (.) → normal quand le serveur ne connaît pas la zone.

Conclusions :

Le SOA (192.168.0.3) doit être configuré pour écouter aussi sur l’IP réseau ou any.

Le résolveur (192.168.0.2) fonctionne, mais il faut déclarer les zones woodytoys.lab et 0.168.192.in-addr.arpa en forward vers le SOA.

Les fichiers de zone semblent corrects, le problème est côté réseau et forward.

2️⃣ Analyse Wireshark

Machine utilisée : Resolver (192.168.0.2)

Output attendu :
Les requêtes DNS sont envoyées au SOA et les réponses correctes sont reçues.

Output obtenu :

Les requêtes envoyées depuis le résolveur vers 192.168.0.3 échouent → connection refused.

Les enregistrements SOA apparaissent dans les réponses du résolveur.

Explications :

Le serveur local (192.168.0.3) n’écoute pas sur l’IP réseau, uniquement sur 127.0.0.1.
→ Toute requête venant de l’extérieur échoue (réseau unreachable / connection refused).

Les SOA apparaissent dans les réponses car :

Lorsqu’un résolveur récursif ne trouve pas une zone, il renvoie l’enregistrement SOA de la zone autoritaire supérieure pour indiquer qu’il est autoritaire mais ne connaît pas le domaine demandé.

Ici, le résolveur renvoie le SOA de la racine (.).

Les résolveurs qui ne peuvent pas joindre ton serveur maître tentent de se baser sur leur cache ou sur les serveurs DNS supérieurs, mais sans succès si le domaine n’est pas publié publiquement.

✅ Résumé des actions nécessaires

Modifier le SOA (192.168.0.3) pour écouter sur l’IP réseau :

listen-on { 127.0.0.1; 192.168.0.3; };


Déclarer les zones sur le résolveur (192.168.0.2) :

zone "woodytoys.lab" IN {
    type forward;
    forwarders { 192.168.0.3; };
};

zone "0.168.192.in-addr.arpa" IN {
    type forward;
    forwarders { 192.168.0.3; };
};




Vérifie que BIND écoute sur le bon IP

Dans ta config :

listen-on { 127.0.0.1; };


Actuellement, il n’écoute que sur localhost.

Si tu veux que ton résolveur (192.168.0.2) puisse interroger le serveur maître (192.168.0.3), il faut ajouter l’IP locale :

listen-on { 127.0.0.1; 192.168.0.3; };

2️⃣ Vérifie les autorisations pour les requêtes

Tu as :

allow-query {127.0.0.1; 192.168.0.0/24;};


✅ Correct : ça permet à ton réseau 192.168.0.0/24 de faire des dig ou pings DNS.
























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




<img width="731" height="332" alt="Capture d&#39;écran 2025-11-24 190635" src="https://github.com/user-attachments/assets/8f6766ff-acbc-48df-a0ac-845462ed3e2b" />
