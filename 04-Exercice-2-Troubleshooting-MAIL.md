# Exercice 2 Troubleshooting MAIL
Auteur(s) : Jeremie Nsenda   
Date :28/12/2025    
Usage des IAGs : Oui uniquement pour la correction d'orthographe.   

## 1. Bug Report
### Symptôme 
Les employés se plaignent de ne pas savoir consulter leurs mails via mutt.
 
### Description du système

  1. Serveur mail  
    > OS : Linux (Ubuntu)  
    > MTA : Postfix 3.4.13  
  
  1. Postes clients  
    > OS : Linux (Ubuntu)  
    > Client mail : mutt  
  
  1. Protocole utilisé  
    > SMTP non sécurisé  
    > Port : 25  

---

## 2. Collecte des symptômes

### Outil 1 – `ip a`

Machine : serveur mail

But : vérifier que le serveur possède une adresse IP valide

Résultat obtenu :      
<img width="1087" height="315" alt="image" src="https://github.com/user-attachments/assets/669daa3e-76c0-4ecd-9e11-8bef3ca3d34b" />


Le serveur dispose bien d’une adresse IP configurée.

### Outil 2 – `ping`

Machine : poste directeur

But : vérifier la connectivité réseau vers le serveur mail

Résultat obtenu :     
<img width="831" height="257" alt="Capture d&#39;écran 2025-12-28 121003" src="https://github.com/user-attachments/assets/3dd7b5cc-2266-49e2-8fd0-2119019405ed" />


Le serveur mail répond correctement.

### Outil 3 – `netstat -nltp`

Machine : serveur mail

But : vérifier si le service SMTP écoute sur le port 25

Résultat obtenu :    
<img width="997" height="153" alt="image" src="https://github.com/user-attachments/assets/87941646-36e7-4f47-94df-d43a32f551d8" />


Postfix écoute bien sur le port 25.


### Outil 4 – `Envoi d’un mail avec mutt`

Machine : poste directeur

Action : envoi d’un mail vers root

Résultat obtenu :          
<img width="674" height="370" alt="image" src="https://github.com/user-attachments/assets/342b3cf4-13a2-4c98-b690-7e04cd3fd64f" />

L’envoi depuis le poste directeur fonctionne correctement.

### Outil 5 – `Logs Postfix`

Machine : serveur mail

Commande : `tail -f /var/log/postfix.log`

Résultat obtenu :      
<img width="1836" height="245" alt="Capture d&#39;écran 2025-12-28 122054" src="https://github.com/user-attachments/assets/7d493130-f259-4dd5-bbe3-5e4fde6a000f" />

Les mails envoyés sont bien traités et déposés dans les boîtes aux lettres locales.

### Outil 6 – `Wireshark`

Machine : poste mail

But : vérifier le trafic SMTP entre le poste client et le serveur

Résultat obtenu :     
<img width="562" height="259" alt="image" src="https://github.com/user-attachments/assets/3295208d-48e9-45da-a09f-03de617d2119" />

Le flux SMTP est correct et les paquets sont transmis sans erreur.

### Outil 7 – `mutt`

Machine : poste mail

But : vérifier que Mutt peut lire les mails

Résultat obtenu :    
<img width="1921" height="994" alt="image" src="https://github.com/user-attachments/assets/c59b9464-ffc1-4dbe-b3eb-b7da608ee18e" />

Mutt fonctionne parfaitement sur le serveur et peut lire les mails présents dans /var/mail.

### Outil 8 – `ls -la ~/.muttrc` 

Machine : poste mail

But : vérifier la configuration personnelle de Mutt pour l’utilisateur root 

Résultat obtenu :   
<img width="672" height="75" alt="image" src="https://github.com/user-attachments/assets/7068ccbc-6a57-4a05-a7d4-1c9c2203c1f2" />
   
`ls: cannot access '/root/.muttrc': No such file or directory`

---

## 3. Identification et description du problème

### Hypothèse 

Après avoir constaté que Mutt fonctionnait correctement sur le serveur mail, j’ai décidé de vérifier les fichiers de configuration de Mutt sur les postes clients, car certains utilisateurs se plaignaient de ne pas pouvoir lire leurs mails.

En explorant les postes, je me rends compte que les fichiers de configuration personnels de Mutt (~/.muttrc) n’existent pas pour ces utilisateurs. Cela signifie que Mutt utilise uniquement la configuration globale.

Hypothèse principale :

Le problème ne vient pas du serveur mail ni de Postfix, puisque :

* Les mails sont bien déposés dans /var/mail.
* Le serveur écoute correctement sur le port SMTP.
* Les envois et réceptions via Mutt fonctionnent parfaitement sur le serveur.

Hypothèses possibles pour le problème rencontré par les utilisateurs :

Absence de configuration personnelle de Mutt sur les postes clients

Sans ~/.muttrc, Mutt peut ne pas savoir où chercher les boîtes aux lettres locales.

Certaines options nécessaires pour afficher correctement les mails peuvent manquer.

Permissions des fichiers de boîte aux lettres

Si les fichiers dans /var/mail ne sont pas accessibles à l’utilisateur, Mutt ne pourra pas les lire.

Différences entre environnements utilisateurs

Les utilisateurs peuvent avoir des profils différents ou utiliser des chemins personnalisés pour leurs mails.

Certains clients peuvent ne pas avoir les dossiers /var/mail correctement montés ou accessibles.

### Conclusion   
Le problème signalé par les utilisateurs est dû aux postes clients et à leur configuration personnelle de Mutt.

---

## 4. Proposition de solution

Créer ou vérifier les fichiers de configuration personnels de Mutt pour les utilisateurs

Bien que Mutt fonctionne avec la configuration globale, il est conseillé de créer un fichier ~/.muttrc pour chaque utilisateur afin d’éviter tout doute ou comportement inattendu.

Exemple minimal de fichier ~/.muttrc pour un utilisateur :

# ~/.muttrc    
set spoolfile=/var/mail/$USER  
set folder=~/Mail    
set mbox_type=mbox    
set record=~/Sent  
set postponed=~/Drafts  
set sort=threads   


Tester la lecture des mails avec Mutt

Sur le poste client, lancer Mutt :

mutt

Vérifier que la boîte aux lettres s’affiche correctement et que les mails sont lisibles.

<img width="403" height="44" alt="Capture d&#39;écran 2025-12-28 140243" src="https://github.com/user-attachments/assets/f56c79f1-559c-4a5d-bf2c-768db5c37da8" />

<img width="1921" height="1023" alt="image" src="https://github.com/user-attachments/assets/5191923c-4cf1-428f-b25a-1ed6cda49fc7" />

