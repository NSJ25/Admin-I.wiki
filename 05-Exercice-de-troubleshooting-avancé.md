# Exercice de troubleshooting avancé

Auteur(s) : Jeremie Nsenda   
Date : 29/12/2025      
Usage des IAGs : Oui uniquement pour la correction d'orthographe.   

## 1. Bug Report

### Symptôme

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.

### Environnement

* Système d’exploitation des serveurs : Ubuntu Server  
* Système d’exploitation des clients : Ubuntu Desktop  

### Serveurs et outils utilisés

| Type de serveur       | Outils / Logiciels utilisés |
|-----------------------|-----------------------------|
| Serveurs dhcp         | DHCP (dhcpd)                |
| Serveurs résolver     | BIND                        |
| Serveurs soa          | BIND                        |
| Serveurs Web          | Apache                      |

---

## 2. Collecte des symptômes

### Outil 1 : `ip a`

Machine : serveur web www

Objectif : vérifier que le serveur web dispose bien d’une adresse IP valide.

Résultat obtenu :            
<img width="1110" height="289" alt="image" src="https://github.com/user-attachments/assets/5f152e9f-54cc-4da6-8d7f-3ffa91c2ebec" />

Le serveur web possède l’adresse IP 192.168.0.4.

### Outil 2 : `ping`

Machine : poste du directeur

Commande : `ping www.woodytoys.lab` et `ping www`

Résultat attendu : Réponses ICMP provenant du serveur web.

Résultat obtenu :       
<img width="770" height="293" alt="Capture d&#39;écran 2025-12-28 202349" src="https://github.com/user-attachments/assets/1de41d1a-f3e2-43b8-8b3f-6624afa3a209" />

* 7 paquets transmis
* 0 reçus  
* Messages Destination Host Unreachable. 
* La résolution DNS retourne l’adresse 192.168.0.7 Or, le serveur web réel est 192.168.0.4. 
* La machine 192.168.0.7 n’est pas joignable

<img width="378" height="108" alt="Capture d&#39;écran 2025-12-29 092029" src="https://github.com/user-attachments/assets/5ff51e33-0de3-43ac-9558-82b4d571410f" />

`ping: www: Name or service not known`

le client n’arrive pas à compléter le nom de domaine automatiquement. Cela indique que le suffixe de domaine fourni par le DHCP n’était pas correct ou absent.

### Outil 3 : `netstat -nltp`

Machine : serveur web www

Résultat attendu : Apache écoute sur 0.0.0.0:80

Résultat obtenu :     
<img width="1005" height="92" alt="image" src="https://github.com/user-attachments/assets/3eedb5eb-93c6-47b7-b567-35b0605372dc" />

Apache écoute uniquement sur 127.0.0.1:80

Apache a été volontairement limité à l’interface loopback


### Outil 4 : `dig`

Machine : poste du directeur

Commande : `dig www.woodytoys.lab` et `dig www`

Résultat obtenu :    
<img width="716" height="474" alt="image" src="https://github.com/user-attachments/assets/08729eab-5411-4802-9c3f-e95828af8e9d" />

`www.woodytoys.lab. 85623 IN A 192.168.0.7`

* Le DNS retourne 192.168.0.7
* L’adresse correcte devrait être 192.168.0.4
* La résolution DNS est incorrecte
* La preuve est technique et irréfutable

<img width="1339" height="485" alt="image" src="https://github.com/user-attachments/assets/55f559b1-45a3-437d-8b25-91fb75dad3bd" />

* Le client a envoyé la requête DNS pour www sans suffixe de domaine complet.
* Le serveur résolveur a renvoyé NXDOMAIN, car il ne trouve pas de correspondance pour www. à la racine du DNS.
* La section AUTHORITY montre que la requête a été renvoyée par le serveur racine, confirmant que le client n’avait pas reçu de suffixe de domaine correct via DHCP.

Outil 5 : `Wireshark`

Machine : poste soa

Observation :   
<img width="1703" height="720" alt="image" src="https://github.com/user-attachments/assets/80a9e6dc-f126-4fc4-9126-24290dfa748a" />

* Le résolveur interroge le serveur faisant autorité (SOA)
* Le SOA répond avec : www.woodytoys.lab → 192.168.0.7
* Le résolveur renvoie exactement cette réponse au client
* La mauvaise adresse IP est fournie directement par le serveur faisant autorité
* Le résolveur n’est pas responsable

### Outil 6 : `tail -f /var/log/apache2/error.log`

Machine : serveur web www

Résultat obtenu :   
<img width="1398" height="77" alt="image" src="https://github.com/user-attachments/assets/12f2684f-b4f8-49ad-93f9-cfb6c536f2fb" />

* Apache démarre correctement
* Aucune erreur fatale n’est signalée
* La configuration est valide

### Outil 7 : `apache2ctl -S`

Machine : serveur web www

Objectif : comprendre comment Apache va décider quel site servir quand une requête HTTP arrive.

Résultat obtenu :
<img width="1789" height="311" alt="Capture d&#39;écran 2025-12-28 214640" src="https://github.com/user-attachments/assets/09305a24-0a8c-4f38-a887-8924f7fcf489" />

L’avertissement AH00558 apparaît parce qu’Apache ne sait pas quel nom utiliser comme nom de serveur principal (fully qualified domain name, FQDN).

Tant que ServerName n’est pas défini globalement ou dans le VirtualHost, Apache utilise 127.0.1.1 par défaut.

### Outil 8 : `cat /etc/resolv.conf`

Machine : Sur un poste client

Objectif : Vérifier que le client applique le suffixe DNS 

Résultat obtenu :   
<img width="455" height="67" alt="image" src="https://github.com/user-attachments/assets/3d298bfa-744f-4fc3-83da-07856d3795a6" />

Ça confirme exactement ce qu’on suspectait : le client utilise actuellement woodytoys.tab comme suffixe DNS.

---

## 3. Identification et description du problème

L’analyse croisée des outils (ping, dig, Wireshark, netstat, logs Apache) met en évidence trois erreurs de configuration distinctes :

### Erreur DNS

Le serveur DNS faisant autorité (SOA) fournit une adresse IP erronée pour www.woodytoys.lab

Cette erreur provient du fichier de zone DNS

### Erreur de configuration Apache

Apache est configuré pour écouter uniquement sur l’interface loopback (127.0.0.1)

L’accès réseau est donc impossible même avec une IP correcte

L’absence de la ligne ServerName dans Apache

### Erreur de configuration DHCP

le problème initial provenait probablement du serveur DHCP, qui distribuait un suffixe de domaine incorrect (option domain-name) aux clients.

Conséquence : les clients ne complétaient pas automatiquement www en www.woodytoys.lab, provoquant des erreurs de type name not known.

Si ce suffixe de domaine n’est pas correct ou absent, quand on tapes ping www ou links http://www, la machine ne sait pas compléter le nom de domaine. Elle ne cherche pas www.woodytoys.lab, mais juste www. Donc la résolution échoue ou passe par des résolveurs externes qui ne connaissent pas ce domaine interne.

Ces trois erreurs combinées expliquent l’impossibilité d’accéder au site web via http://www.

---

## 4. Proposition de solution

### DNS

Corriger l’enregistrement A de www.woodytoys.lab pour qu’il pointe vers 192.168.0.4   

<img width="663" height="161" alt="image" src="https://github.com/user-attachments/assets/e5f8dc34-9376-40b9-b19e-fdbb43f2d848" />

<img width="455" height="153" alt="image" src="https://github.com/user-attachments/assets/52bc2629-8c6c-4b8c-bddb-20b1ee88b126" />

Redémarrer le service DNS

<img width="1621" height="731" alt="image" src="https://github.com/user-attachments/assets/81f4fe49-622f-4ca0-b9fb-828aac9dfe87" />

### Apache

Modifier la directive Listen afin qu’Apache écoute sur 0.0.0.0:80

Définition globale du nom de serveur pour éviter l'avertissement AH00558 : ServerName www.woodytoys.lab

<img width="328" height="238" alt="Capture d&#39;écran 2025-12-28 212630" src="https://github.com/user-attachments/assets/94eba959-04f1-400f-b696-80d7bc4b7de6" />     

<img width="452" height="203" alt="image" src="https://github.com/user-attachments/assets/b2800bfe-2be0-4a46-9ef7-bc7a141df024" />      

<img width="498" height="72" alt="image" src="https://github.com/user-attachments/assets/8e4ca8a0-6946-43ae-9ab0-ec15606f3f29" />

Redémarrer le service Apache

<img width="778" height="158" alt="image" src="https://github.com/user-attachments/assets/2ccedf71-b6eb-40d6-9461-b00935bcef85" />

### DHCP

Configurer correctement le serveur DHCP pour fournir le suffixe de domaine par défaut aux clients :

<img width="519" height="167" alt="Capture d&#39;écran 2025-12-29 091848" src="https://github.com/user-attachments/assets/5ff8c21d-2257-4308-9a7f-a5b7689f5536" />

<img width="514" height="169" alt="image" src="https://github.com/user-attachments/assets/82c47e92-2559-4f15-9156-9df5cda3d30b" />

Redémarrer le service DHCP

<img width="292" height="98" alt="image" src="https://github.com/user-attachments/assets/1f87f3b7-4291-4cd7-82b4-c67d1f09f3a4" />

### Résultats 

<img width="807" height="590" alt="image" src="https://github.com/user-attachments/assets/45b9dafd-8f93-4574-b048-adbaa37c5b3b" />

<img width="926" height="605" alt="image" src="https://github.com/user-attachments/assets/9e4a002f-2219-4b10-8619-e3bb6761f574" />

