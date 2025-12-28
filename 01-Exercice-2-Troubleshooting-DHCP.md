# Exercice 2 Troubleshooting DHCP

Auteur(s) : Jeremie Nsenda   
Date :     
Usage des IAGs :  Oui uniquement pour la correction d'orthographe.   

## 1. Bug Report

Pendant vos congés annuels, le consultant est à nouveau passé dans l'entreprise, et depuis, les employés et le directeur de WoodyToys deviennent fous : un seul poste semble pouvoir se connecter à Internet à la fois, bien que de manière assez instable.  Plus étrange encore : parfois, la connexion s'interrompt sur un poste, et un autre poste retrouve sa connectivité immédiatement !  Le directeur est prêt à jurer que le réseau est hanté... 

Impact :
* Les employés ne peuvent pas travailler efficacement.
* Les connexions Internet sont instables et intermittentes.

---

## 2. Collecte des symptômes

### Symptômes observés 

* Après avoir démarré le serveur DHCP, les clients ont commencé à obtenir des adresses IP, mais les deux postes recevaient la même adresse IP, provoquant des conflits intermittents.
* La connectivité semblait “passer d’un poste à l’autre” : lorsqu’un poste perdait la connexion, l’autre retrouvait immédiatement la connectivité.

### Outils utilisés 
* ip a / ifconfig pour vérifier les adresses IP des machines.
* ping pour tester la connectivité vers Internet.
* Wireshark pour analyser le trafic réseau et les requêtes DHCP.
* Journaux du serveur DHCP (/var/log/syslog ou sortie dhcpd -d) pour identifier les offres et conflits d’adresses IP.

---

## 3. Identification et description du problème

### Actions effectuées
1. Démarrage du serveur DHCP : attribution d’adresse IP via logs (dhcpd -d).











---

## 4. Proposition de solution




