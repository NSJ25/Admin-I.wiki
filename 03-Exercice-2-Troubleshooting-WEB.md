# Exercice 2 Troubleshooting WEB

Auteur(s) : Jeremie Nsenda  
Date : 29/12/2025   
Usage des IAGs : Oui uniquement pour la correction d'orthographe.

## 1. Bug Report

L'entreprise Woodytoys vous contacte car son serveur web semble capricieux depuis la dernière maintenance, effectuée à nouveau par le même stagiaire que précédemment. Le serveur gère toujours deux sites : le site www.woodytoys.lab et le site blog.woodytoys.lab.  

Aujourd'hui, le site http://www.woodytoys.lab refuse de s'afficher.  Par contre, la page d'accueil est bel et bien accessible via http://www.woodytoys.lab/index.html.  Le blog, quant à lui, ne semble pas touché par la même bizarrerie.  

### Environnement

* Système d’exploitation serveurs : Ubuntu Server 
* Système d’exploitation clients : Ubuntu Desktop 
* Logiciel / service concerné : Apache HTTP Server 
* Clients utilisés : Lynks 
* Contexte : Environnement de troubleshooting web, accès aux sites via HTTP


<img width="845" height="438" alt="Capture d&#39;écran 2025-12-29 134045" src="https://github.com/user-attachments/assets/18243808-03a9-43bc-89b7-72fdc3f02aa9" />  

<img width="818" height="362" alt="Capture d&#39;écran 2025-12-29 134116" src="https://github.com/user-attachments/assets/468e71e1-8200-4496-9ebf-c2025f1e184d" />  

<img width="696" height="346" alt="Capture d&#39;écran 2025-12-29 134157" src="https://github.com/user-attachments/assets/c383b128-87a3-4fd9-b027-d7cabdb20a84" />  

---

## 2. Collecte des symptômes

### Outil 1 : `ip a`

Machine : serveur web www

Objectif : vérifier que le serveur web dispose bien d’une adresse IP valide.

Résultat obtenu :    
<img width="1115" height="289" alt="image" src="https://github.com/user-attachments/assets/0e016ee4-06b3-4a8e-9a7c-62a3fadd7eb3" />
            
Le serveur web possède l’adresse IP 192.168.0.4.

### Outil 2 : `ping`

Machine : poste du directeur

Commande : `ping www.woodytoys.lab` 

Résultat attendu : Réponses ICMP provenant du serveur web.

Résultat obtenu :   
<img width="848" height="250" alt="Capture d&#39;écran 2025-12-29 134253" src="https://github.com/user-attachments/assets/680fffc7-390f-42d6-a3d4-864e221f029a" />

Les réponses ICMP sont bien reçues depuis l’adresse IP du serveur web.
 
### Outil 3 : `netstat -nltp`

Machine : serveur web www

Résultat attendu : Apache écoute sur 0.0.0.0:80

Résultat obtenu :       
<img width="1054" height="116" alt="image" src="https://github.com/user-attachments/assets/02ba61fd-0119-49ac-ae93-f128381ad212" />

:::80 → Apache écoute sur tous les interfaces sur le port 80 (HTTP standard).

Outil 4 : `Wireshark`

Machine : serveur web www

Observation :    
<img width="1847" height="821" alt="image" src="https://github.com/user-attachments/assets/2585c240-7fe3-4110-8005-47bc3e09f636" />

Toutes les requêtes HTTP (Links, auditeurs.labs, blog…) se font sur le port 80.

### Outil 5 : `tail -f /var/log/apache2/error.log`

Machine : serveur web www

Résultat obtenu :    
<img width="1633" height="215" alt="image" src="https://github.com/user-attachments/assets/1d48817b-241c-4e7c-a799-f9078d6d4672" />

* Apache démarre correctement
* Aucune erreur fatale n’est signalée
* La configuration est valide

### Outil 6 : `apache2ctl -S`

Machine : serveur web www

Objectif : comprendre comment Apache va décider quel site servir quand une requête HTTP arrive.

Résultat obtenu :   
<img width="647" height="270" alt="Capture d&#39;écran 2025-12-29 140333" src="https://github.com/user-attachments/assets/a8884724-fd3a-45d6-af5d-f384b0b0dcc6" />

* Apache utilise des VirtualHosts basés sur le nom sur le port 80 (Host header)
* Le VirtualHost par défaut sur le port 80 est blog.woodytoys.lab
* Les deux VirtualHosts existent bien sur le port 80
* La sélection dépend du Host: envoyé par le client et de la capacité d’Apache à servir correctement /

---

## 3. Identification et description du problème

L’analyse des différents outils de diagnostic montre que :

Le serveur web est joignable sur le réseau et dispose d’une adresse IP valide.

* Apache est démarré correctement et écoute sur le port 80.
* Les requêtes HTTP arrivent bien sur le serveur et sont traitées sans erreur.
* Le fichier index.html du site www.woodytoys.lab existe et est accessible lorsqu’il est demandé explicitement.
* Le site blog.woodytoys.lab fonctionne normalement.

La commande apache2ctl -S révèle que les deux sites sont configurés comme NameVirtualHosts sur le port 80 et que le VirtualHost par défaut est blog.woodytoys.lab.

Lorsqu’un client accède à http://www.woodytoys.lab, Apache doit servir la ressource /. Pour cela, il s’appuie sur la directive `DirectoryIndex` afin de déterminer automatiquement le fichier à afficher. Or, cette directive est absente, incorrecte ou inopérante dans la configuration du VirtualHost www.woodytoys.lab.

En conséquence, Apache ne parvient pas à résoudre correctement l’URL racine / pour ce site.
L’accès direct au fichier index.html fonctionne, car il contourne le mécanisme de recherche du fichier d’index.

Le problème est donc dû à une mauvaise configuration du VirtualHost www.woodytoys.lab, plus précisément liée à la gestion du fichier d’index.

---

## 4. Proposition de solution

Vérifier et corriger le fichier de configuration du VirtualHost www.woodytoys.lab `(/etc/apache2/sites-available/www-woodytoys-lab.conf)` en y ajoutant explicitement la directive DirectoryIndex

<img width="856" height="675" alt="image" src="https://github.com/user-attachments/assets/4280018a-7b17-4372-ad2f-62f1439f7ec1" />

<img width="903" height="678" alt="image" src="https://github.com/user-attachments/assets/b49d041c-831d-4840-b2ca-055069387f9c" />

### Résultats

<img width="993" height="210" alt="image" src="https://github.com/user-attachments/assets/78d6eb8a-a8e7-4d87-a68c-749d1f68e001" />

