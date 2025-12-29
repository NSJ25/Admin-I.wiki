# Exercice 2 Troubleshooting DHCP

Auteur(s) : Jeremie Nsenda   
Date : 09/11/2025     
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

### Actions effectuées

1. Démarrage du serveur DHCP : attribution d’adresse IP via logs (dhcpd -d).  
<img width="1683" height="899" alt="image" src="https://github.com/user-attachments/assets/5b86806c-a1c0-4ae3-b414-3980dd06d4c8" />

`DHCPDISCOVER from 16:61:f9:6f:b0:22 via eth0: network 192.168.0.0/24: no free leases`

Le client (ici 16:61:f9:6f:b0:22) envoie une requête DHCP pour obtenir une IP.
Le serveur répond qu’il n’y a pas de "leases" libres (pas d’adresses disponibles) sur ce réseau.
Puis ensuite, on voit la même IP répété :

`DHCPOFFER on 192.168.0.10 to a6:9d:d5:43:f9:be via eth0`  
`DHCPOFFER on 192.168.0.10 to 16:61:f9:6f:b0:22 via eth0`

Le serveur propose toujours la même IP (192.168.0.10) à deux machines différentes.
C’est exactement ce qui crée le conflit et l’instabilité : une machine prend l’IP, et l’autre n’a rien jusqu’à ce que l’IP soit relâchée.

En résumé : Le message no free leases dans la sortie debug du serveur DHCP est l’indicateur clair que la plage d’IP du DHCP est trop petite et qu’il n’a qu’une seule IP à distribuer.

2. Vérification des interfaces réseau sur les postes clients (ip a, ifconfig).   
<img width="1722" height="911" alt="image" src="https://github.com/user-attachments/assets/53e076cd-b756-42a5-a13f-1f5ac5bbccff" />

3. Capture du trafic réseau pour confirmer les demandes DHCP (DHCPDISCOVER).
<img width="1707" height="909" alt="image" src="https://github.com/user-attachments/assets/b66dc6ef-9444-4212-80d1-a2256d768991" />

---

## 3. Identification et description du problème

### Constatations 

* La plage d’adresses IP définie sur le serveur DHCP est trop courte  → un seul poste peut obtenir une IP à la fois.
* Le serveur DHCP renvoie des messages “no free leases” lorsque plusieurs machines demandent une IP simultanément.
* La durée de bail DHCP est très courte, ce qui provoque des changements d’IP fréquents et instabilité du réseau.

### Problème principal 

Limitation de la plage DHCP et bail trop court → empêche plusieurs machines d’obtenir une IP stable.

---

## 4. Proposition de solution

### Solutions mises en place 

1. Augmentation de la plage DHCP pour inclure plusieurs adresses ip :

`range 192.168.0.10 192.168.0.20;`

2. Allongement du temps de bail DHCP pour assurer une IP stable :

`default-lease-time 7200;`    
`max-lease-time 7200;`

3. Redémarrage du serveur DHCP :

`dhcpd -d`

### Analyse du fichier de configuration dhcpd.conf 

* La plage d’adresses IP disponible. (192.168.0.10 à 192.168.0.10)
* Le temps de lease. 12

### Modification de la configuration

* Extension de la plage d’adresses IP pour inclure plusieurs adresses.
* Augmentation du temps de lease à une valeur raisonnable (ex. 2 heures).

<img width="1715" height="915" alt="image" src="https://github.com/user-attachments/assets/c579ba2a-78ab-453f-81da-08d4c6d6a4ff" />

* Redémarrage du serveur DHCP pour appliquer les changements.
* Vérification : tous les postes reçoivent désormais une IP unique et stable.

<img width="1695" height="907" alt="image" src="https://github.com/user-attachments/assets/850b45f9-9c95-42c4-9ad9-fb7dd58e9ab6" />

<img width="1606" height="857" alt="image" src="https://github.com/user-attachments/assets/86847e9e-d908-4093-ad5d-5cf64f166664" />

### Conclusion

Le problème d’instabilité du réseau chez WoodyToys était dû à :

* Une plage d’adresses DHCP trop restreinte (1 seule adresse disponible).
* Un temps de lease très court (12 secondes).

Après l’extension de la plage DHCP et l’augmentation de la durée du bail, le réseau fonctionne de manière stable, et chaque poste reçoit une adresse IP unique.
