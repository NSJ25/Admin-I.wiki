# Exercice 1 Troubleshooting WEB

Auteur(s) : Jeremie Nsenda   
Date : 29/12/2025   
Usage des IAGs : Oui uniquement pour la correction d'orthographe.  

## 1. Bug Report
L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée par un stagiaire.  Le serveur gère deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  Actuellement, l'adresse blog.woodytoys.lab affiche le site web principal au lieu du blog lui-même!

### Environnement

* Système d’exploitation serveurs : Ubuntu Server 
* Système d’exploitation clients : Ubuntu Desktop 
* Logiciel / service concerné : Apache HTTP Server 
* Clients utilisés : Lynks 
* Contexte : Environnement de troubleshooting web, accès aux sites via HTTP

### Étapes pour reproduire

Depuis une machine client Ubuntu, ouvrir un terminal.

Exécuter la commande : `links http://www.woodytoys.lab`       
<img width="570" height="251" alt="image" src="https://github.com/user-attachments/assets/992009e2-a2d0-43c3-a182-8eb42f3bc8ea" />

La page www s’affiche correctement.

Exécuter la commande : `links http://blog.woodytoys.lab`       
<img width="534" height="244" alt="image" src="https://github.com/user-attachments/assets/71795987-db33-4b1b-961d-443055cd9852" />

La page qui s’affiche est celle de www, au lieu de la page de blog.

###  Résultat observé

La page affichée pour blog.woodytoys.lab est identique à celle de www.woodytoys.lab, malgré l’URL différente.

###  Résultat attendu

La page affichée pour blog.woodytoys.lab doit être distincte et correspondre au contenu du blog, comme configuré sur le serveur Apache.

---

## 2. Collecte des symptômes

### Outil 1 : `ip a`

Machine : serveur web www

Objectif : vérifier que le serveur web dispose bien d’une adresse IP valide.

Résultat obtenu :   
<img width="1144" height="315" alt="image" src="https://github.com/user-attachments/assets/50c97a0a-ab2d-4a34-accc-d472117dcba4" />
            
Le serveur web possède l’adresse IP 192.168.0.4.

### Outil 2 : `ping`

Machine : poste du directeur

Commande : `ping www.woodytoys.lab` 

Résultat attendu : Réponses ICMP provenant du serveur web.

Résultat obtenu :             
<img width="847" height="223" alt="image" src="https://github.com/user-attachments/assets/3f2b5290-5e48-4768-bb0c-23ba37da1456" />

Les réponses ICMP sont bien reçues depuis l’adresse IP du serveur web.

### Outil 3 : `netstat -nltp`

Machine : serveur web www

Résultat attendu : Apache écoute sur 0.0.0.0:80

Résultat obtenu :          
<img width="1008" height="135" alt="Capture d&#39;écran 2025-12-29 112433" src="https://github.com/user-attachments/assets/a8eb32f1-619a-475b-906b-fc79d9325704" />

* tcp6 → Apache écoute sur des sockets IPv6, mais en général ça permet aussi IPv4 grâce à la compatibilité ::: (équivalent de 0.0.0.0 pour IPv4).
* :::80 → Apache écoute sur tous les interfaces sur le port 80 (HTTP standard).
* :::8000 → Apache écoute aussi sur le port 8000 (souvent utilisé pour test ou serveur secondaire).
* LISTEN → le service est prêt à accepter des connexions.
* PID 978/apache2 → le processus apache2 avec le PID 978 est celui qui écoute.

Outil 4 : `Wireshark`

Machine : serveur web www

Observation :        
<img width="1840" height="847" alt="image" src="https://github.com/user-attachments/assets/9c86cc29-d7a7-4788-b36d-c2e5f8ee7e2c" />   

* Toutes les requêtes HTTP (Links, auditeurs.labs, blog…) se font sur le port 80.
* Pour le blog : le client essaie sur 80, mais Apache ne relie pas ce port à blog.woodytoys.lab parce que le VirtualHost est configuré sur 8000.

<img width="1822" height="423" alt="image" src="https://github.com/user-attachments/assets/20e42551-bd00-460e-b4f9-0c22fdfe747d" />

* HTTP/1.1 200 OK → la requête a été traitée correctement.
* Server: Apache/2.4.41 (Ubuntu) → version d’Apache utilisée.
* Content-Length: 10918 → le serveur renvoie bien le contenu attendu.
* Keep-Alive → la connexion reste ouverte pour d’éventuelles requêtes suivantes.
* Content-Type: text/html → le contenu est bien du HTML.
* Cela signifie que localement, ou depuis une machine qui résout correctement www.woodytoys.lab et blog.woodytoys.lab, les sites fonctionnent.

### Outil 5 : `tail -f /var/log/apache2/error.log`

Machine : serveur web www

Résultat obtenu :          
<img width="1427" height="77" alt="image" src="https://github.com/user-attachments/assets/ab16d6ae-eb98-439e-938c-cc7c8d84dcd4" />

* Apache démarre correctement
* Aucune erreur fatale n’est signalée
* La configuration est valide

### Outil 6 : `apache2ctl -S`

Machine : serveur web www

Objectif : comprendre comment Apache va décider quel site servir quand une requête HTTP arrive.

Résultat obtenu :   
<img width="1001" height="332" alt="Capture d&#39;écran 2025-12-29 120124" src="https://github.com/user-attachments/assets/8f5b0d3d-5cb5-445a-bd28-1928ecd75251" />

* Le VirtualHost pour le blog est configuré pour 8000 :
* Mais Apache n’écoute pas sur le port 8000, donc ce VirtualHost ne peut jamais recevoir de requêtes.

---

## 3. Identification et description du problème

Après analyse des symptômes et des outils de diagnostic :

* Le site www.woodytoys.lab fonctionne correctement sur le port 80.
* Le site blog.woodytoys.lab est configuré dans Apache pour écouter sur le port 8000, mais le serveur Apache n’écoute pas sur ce port.
* Toutes les requêtes HTTP des clients (navigateur ou Links) arrivent sur le port 80, même pour le blog.
* Aucun message d’erreur n’apparaît dans les logs Apache : le problème est purement configurationnel, lié à un mauvais port dans le VirtualHost du blog.
* Le blog n’est pas servi correctement parce que le VirtualHost correspondant est configuré sur un port différent (8000) de celui sur lequel les clients envoient leurs requêtes (80).

---

## 4. Proposition de solution

Pour corriger ce problème, il faut que le VirtualHost du blog corresponde à un port sur lequel Apache écoute et que les clients utilisent :

Modifier le fichier de configuration du blog `(/etc/apache2/sites-available/blog-woodytoys-lab.conf)` :  
<img width="865" height="675" alt="image" src="https://github.com/user-attachments/assets/68544ac6-d711-4676-b17a-0d94b61ec911" />  
  
<img width="877" height="678" alt="image" src="https://github.com/user-attachments/assets/1354e689-4dcc-4260-8776-e34da2f4c05b" />

### Résultats

<img width="532" height="169" alt="image" src="https://github.com/user-attachments/assets/3e530e29-4cc6-43bf-823e-fe831dd3d286" />

<img width="513" height="164" alt="image" src="https://github.com/user-attachments/assets/10f29cd9-3f29-4945-9506-80760b0e679b" />


