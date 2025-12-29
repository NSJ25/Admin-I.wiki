# Exercice 1 Troubleshooting MAIL

Auteur(s) : Jeremie Nsenda   
Date : 28/12/2025    
Usage des IAGs : Oui uniquement pour la correction d'orthographe.  


## 1. Bug Report

### Symptôme

Les employés parviennent à consulter leurs emails via mutt, mais ne parviennent pas à en envoyer.
Lors de l’envoi d’un message, une erreur SMTP est retournée et le message n’est pas délivré.
 
### Description du système

  1. Serveur mail  
    > OS : Linux (Debian)  
    > MTA : Postfix 3.4.13  
  
  1. Postes clients  
    > OS : Linux  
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
<img width="1082" height="309" alt="image" src="https://github.com/user-attachments/assets/223f134a-51a2-400f-ac30-f817029b4d25" />

Le serveur dispose bien d’une adresse IP configurée.

### Outil 2 – `ping`

Machine : poste directeur

But : vérifier la connectivité réseau vers le serveur mail

Résultat obtenu :  
<img width="820" height="246" alt="image" src="https://github.com/user-attachments/assets/d98878c7-7758-4165-b9b6-2889534fcc4a" />

Le serveur mail répond correctement.

### Outil 3 – `netstat -nltp`

Machine : serveur mail

But : vérifier si le service SMTP écoute sur le port 25

Résultat obtenu :  
<img width="1024" height="143" alt="image" src="https://github.com/user-attachments/assets/a585ba36-463a-416a-87af-460bb343bebf" />

Postfix écoute bien sur le port 25.


### Outil 4 – `Envoi d’un mail avec mutt`

Machine : poste directeur

Action : envoi d’un mail vers atelier

Résultat obtenu :      
<img width="645" height="246" alt="Capture d&#39;écran 2025-12-28 101446" src="https://github.com/user-attachments/assets/b0df1afb-5544-4d9e-bbe3-a599d114daac" />

`554 5.7.1 <atelier>: Recipient address rejected: Access denied`   
Postfix ne reconnaît pas l’adresse comme un destinataire valide

Déduction : le problème se situe au niveau du serveur SMTP lors de la phase de remise du message.

### Outil 5 – `Logs Postfix`

Machine : serveur mail

Commande : `tail -f /var/log/postfix.log`

Résultat obtenu :  
<img width="1838" height="237" alt="image" src="https://github.com/user-attachments/assets/c158254c-7b84-4e1e-a384-1905314f75a0" />

### Décryptage morceau par morceau : 

  1. `connect from unknown[192.168.0.10]`  
    > IP cliente identifiée    
    > directeur : 192.168.0.10  
    > Postfix la considère comme unknown donc hors `mynetworks`   
  1. `NOQUEUE`  
    > Message rejeté avant d’entrer dans la file, pas un problème de queue et pas un problème de transport.  
  1. `RCPT`  
    > Le rejet se fait au niveau du destinataire typique d’un relay interdit  

---

## 3. Identification et description du problème

### Hypothèse

Le rejet SMTP 554 5.7.1 est causé par une mauvaise autorisation réseau. L’adresse IP cliente 192.168.0.10 n’est sûrement pas incluse dans le paramètre mynetworks, ce qui déclenche la règle reject_unauth_destination lors de la commande RCPT TO.

Le serveur Postfix considère le poste directeur comme non autorisé, car son adresse IP ne fait pas partie des réseaux autorisés à relayer des emails.

Le paramètre mynetworks de Postfix est mal configuré.

### Vérification dans la configuration

Dans /etc/postfix/main.cf, la plage réseau autorisée ne correspond pas au réseau réel des postes clients.

<img width="546" height="202" alt="image" src="https://github.com/user-attachments/assets/7e328ac6-ed94-46c4-a479-388688792fed" />

---

## 4. Proposition de solution

Modification du paramètre mynetworks :  
<img width="561" height="212" alt="image" src="https://github.com/user-attachments/assets/30dc8753-92fa-4f1d-9186-531330acb978" />

Puis rechargement de la configuration : `postfix reload`

### Test 1 – Envoi via mutt

Depuis le poste directeur

Envoi d’un mail vers root

Résultat :   
<img width="911" height="489" alt="image" src="https://github.com/user-attachments/assets/89b8752f-b87c-4bc2-8277-411051e61c2f" />

<img width="903" height="293" alt="image" src="https://github.com/user-attachments/assets/e5292e2d-e959-4a0d-bb2f-31dbb8ee6f0d" />

<img width="1860" height="310" alt="Capture d&#39;écran 2025-12-28 113759" src="https://github.com/user-attachments/assets/1bbc5744-1b2b-491f-8e6d-c20307234015" />

<img width="1917" height="1028" alt="image" src="https://github.com/user-attachments/assets/f5ffa0d5-0852-4420-a86c-6d5ad5a92988" />

Le message est envoyé avec succès.