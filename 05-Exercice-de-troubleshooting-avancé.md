# Exercice de troubleshooting avancé

Auteur(s) : Jeremie Nsenda   
Date :       
Usage des IAGs : Oui uniquement pour la correction d'orthographe.   

## 1. Bug Report

### Symptôme

Le directeur a l'habitude d'accéder au site web interne de l'entreprise en tapant l'URL raccourcie "http://www" dans son navigateur.  Depuis peu, cela ne fonctionne plus.  

Récemment, le stagiaire a été renvoyé suite à une accumulation d'erreurs.  Il semblerait qu'il soit parti fâché, en laissant quelques "surprises" dans les configurations.

je fais un ip a pour voir si le www a bien une addresse ip
<img width="1110" height="289" alt="image" src="https://github.com/user-attachments/assets/5f152e9f-54cc-4da6-8d7f-3ffa91c2ebec" />

je fais un ping a www
<img width="770" height="293" alt="Capture d&#39;écran 2025-12-28 202349" src="https://github.com/user-attachments/assets/1de41d1a-f3e2-43b8-8b3f-6624afa3a209" />
Faits indiscutables :

Le serveur web est 192.168.0.4 ✔️

[www.woodytoys.lab](http://www.woodytoys.lab/)
 résout vers 192.168.0.7 ❌

Cette IP ne correspond pas au serveur

La machine 192.168.0.7 n’est pas joignable

D’où :

0 received

Destination Host Unreachable

👉 Ce n’est PAS un problème réseau
👉 Ce n’est PAS Apache
👉 C’est un problème de résolution de nom


je fais un netstat -nltp pour voir s'il ecoute sur le bon port
<img width="1005" height="92" alt="image" src="https://github.com/user-attachments/assets/3eedb5eb-93c6-47b7-b567-35b0605372dc" />
je constate qu'il ecoute sur le localhost

Apache a été volontairement limité à 127.0.0.1

💡 Impact :

Le site marche localement

Mais plus sur le réseau

Le directeur ne peut plus utiliser http://www

🛠 Correction :

Apache doit écouter sur toutes les interfaces (0.0.0.0:80)


la capture wireshark 
<img width="1620" height="526" alt="image" src="https://github.com/user-attachments/assets/b7db2403-e92a-4d8c-851c-58fcba33cd83" />

Le résolveur interroge le serveur faisant autorité (SOA)

Le SOA répond avec :

www.woodytoys.lab → 192.168.0.7


Le résolveur renvoie ensuite exactement la même réponse au client

👉 La mauvaise IP vient bien du SOA




dig
<img width="716" height="474" alt="image" src="https://github.com/user-attachments/assets/08729eab-5411-4802-9c3f-e95828af8e9d" />
Parfait. Là, avec ce dig, tu as une preuve technique irréfutable. On va l’exploiter correctement, comme on le ferait dans un rapport ou à l’oral.

1️⃣ Lecture précise du résultat dig
www.woodytoys.lab. 85623 IN A 192.168.0.7


👉 Conclusion directe

Le DNS retourne 192.168.0.7

Or le serveur web réel est 192.168.0.4

Donc la résolution DNS est fausse

✔️ Ce n’est plus une hypothèse
✔️ Ce n’est plus “peut-être Apache”
✔️ C’est factuel

log apache
<img width="1398" height="77" alt="image" src="https://github.com/user-attachments/assets/12f2684f-b4f8-49ad-93f9-cfb6c536f2fb" />
Ce que ces logs confirment tail -f /var/log/apache2/error.log


✔️ Apache fonctionne
✔️ Configuration valide
✔️ Le problème n’est pas :

un module manquant

un fichier de conf cassé

une erreur fatale Apache



apache2ctl -S
<img width="1789" height="311" alt="Capture d&#39;écran 2025-12-28 214640" src="https://github.com/user-attachments/assets/09305a24-0a8c-4f38-a887-8924f7fcf489" />

<img width="848" height="650" alt="Capture d&#39;écran 2025-12-28 215459" src="https://github.com/user-attachments/assets/1a5d1049-b812-422b-827c-2e7c958b0a12" />


Exactement, ce que tu observes est normal tant que ServerName n’est pas défini.

Pour résumer :

L’avertissement AH00558 apparaît parce qu’Apache ne sait pas quel nom utiliser comme nom de serveur principal (fully qualified domain name, FQDN).

Tant que ServerName n’est pas défini globalement ou dans le VirtualHost, Apache utilise 127.0.1.1 par défaut.

Cela n’empêche pas Apache de fonctionner, mais cela :

Génère un avertissement à chaque démarrage

Peut créer des incohérences pour les redirections ou VirtualHost multiples




Formulation “niveau examen” (clé en main) hypothese

L’analyse DNS à l’aide de dig et de captures réseau montre que le résolveur relaie correctement les réponses reçues du serveur faisant autorité (SOA).
Celui-ci fournit cependant une adresse IP erronée pour le nom www.woodytoys.lab, ce qui indique une mauvaise configuration du fichier de zone DNS.
Par ailleurs, les services réseau, notamment Apache, sont configurés pour n’écouter que sur l’interface loopback, ce qui empêche l’accès depuis le réseau.
Le dysfonctionnement global est donc dû à deux erreurs de configuration distinctes.


---

## 2. Collecte des symptômes





---

## 3. Identification et description du problème

L’analyse croisée des outils (ping, dig, Wireshark, netstat, logs Apache) met en évidence deux erreurs de configuration distinctes :

Erreur DNS

Le serveur DNS faisant autorité (SOA) fournit une adresse IP erronée pour www.woodytoys.lab

Cette erreur provient du fichier de zone DNS

Erreur de configuration Apache

Apache est configuré pour écouter uniquement sur l’interface loopback (127.0.0.1)

L’accès réseau est donc impossible même avec une IP correcte

Ces deux erreurs combinées expliquent l’impossibilité d’accéder au site web via http://www.


---

## 4. Proposition de solution

4.1 Corrections à effectuer

DNS

Corriger l’enregistrement A de www.woodytoys.lab pour qu’il pointe vers 192.168.0.4
<img width="663" height="161" alt="image" src="https://github.com/user-attachments/assets/e5f8dc34-9376-40b9-b19e-fdbb43f2d848" />

<img width="455" height="153" alt="image" src="https://github.com/user-attachments/assets/52bc2629-8c6c-4b8c-bddb-20b1ee88b126" />

Recharger la configuration DNS

Apache
<img width="328" height="238" alt="Capture d&#39;écran 2025-12-28 212630" src="https://github.com/user-attachments/assets/94eba959-04f1-400f-b696-80d7bc4b7de6" />

<img width="452" height="203" alt="image" src="https://github.com/user-attachments/assets/b2800bfe-2be0-4a46-9ef7-bc7a141df024" />

Modifier la directive Listen afin qu’Apache écoute sur 0.0.0.0:80

Redémarrer le service Apache

---










<img width="317" height="73" alt="image" src="https://github.com/user-attachments/assets/0a684fd9-0978-434c-894b-8769f5cd39f3" />
Parfait, tu as posté le contenu complet de apache2.conf.

Pour corriger le message AH00558, tu peux ajouter une directive globale ServerName à la fin de ce fichier. Par exemple :

# Définition globale du nom de serveur pour éviter l'avertissement AH00558
ServerName www.woodytoys.lab


Puis :

apache2ctl configtest   # Vérifie la syntaxe
systemctl restart apache2  # Redémarre Apache
apache2ctl -S           # Vérifie que l'avertissement a disparu


💡 Notes importantes :

Cette directive n’est pas strictement obligatoire pour qu’Apache fonctionne, mais elle évite l’avertissement et les problèmes liés aux redirections.

Tu peux aussi définir ServerName dans chaque VirtualHost individuel pour chaque site si tu en as plusieurs.

Maintenant que ton ports.conf écoute sur 0.0.0.0:80, Apache sera accessible depuis le réseau.

Si tu veux, je peux te montrer une configuration minimale complète d’Apache pour ton site www.woodytoys.lab, incluant VirtualHost, ServerName, et écoute sur toutes les interfaces, prête à copier-coller. Veux‑tu que je fasse ça ?











2.1 Vérification de la configuration réseau du serveur web

Outil utilisé : ip a
Machine : serveur web www

Objectif : vérifier que le serveur web dispose bien d’une adresse IP valide.

Résultat attendu (situation normale) :

Une adresse IP cohérente avec le plan d’adressage du réseau.

Résultat obtenu :

Le serveur web possède l’adresse IP 192.168.0.4.

Déduction :

Le serveur web est correctement configuré au niveau réseau.

2.2 Test de connectivité vers le nom www

Outil utilisé : ping
Machine : poste du directeur

Commande :

ping www.woodytoys.lab


Résultat attendu :

Réponses ICMP provenant du serveur web.

Résultat obtenu :

7 paquets transmis

0 reçus

Messages Destination Host Unreachable

Analyse :

La résolution DNS retourne l’adresse 192.168.0.7

Or, le serveur web réel est 192.168.0.4

La machine 192.168.0.7 n’est pas joignable

Conclusion intermédiaire :

❌ Ce n’est pas un problème réseau

❌ Ce n’est pas un problème Apache

✔️ C’est un problème de résolution de nom DNS

2.3 Vérification de l’écoute d’Apache

Outil utilisé : netstat -nltp
Machine : serveur web www

Résultat attendu :

Apache écoute sur 0.0.0.0:80

Résultat obtenu :

Apache écoute uniquement sur 127.0.0.1:80

Déduction :

Apache a été volontairement limité à l’interface loopback

Impact :

Le site fonctionne localement

Le site est inaccessible depuis le réseau

Le directeur ne peut plus accéder à http://www/

2.4 Analyse DNS avec Wireshark

Outil utilisé : Wireshark
Machine : poste client

Observation :

Le résolveur interroge le serveur faisant autorité (SOA)

Le SOA répond avec :

www.woodytoys.lab → 192.168.0.7


Le résolveur renvoie exactement cette réponse au client

Déduction :

La mauvaise adresse IP est fournie directement par le serveur faisant autorité

Le résolveur n’est pas responsable

2.5 Vérification DNS avec dig

Outil utilisé : dig
Machine : poste du directeur

Commande :

dig www.woodytoys.lab


Résultat obtenu :

www.woodytoys.lab. 85623 IN A 192.168.0.7


Analyse :

Le DNS retourne 192.168.0.7

L’adresse correcte devrait être 192.168.0.4

Conclusion :

La résolution DNS est incorrecte

La preuve est technique et irréfutable

2.6 Vérification des logs Apache

Outil utilisé : tail -f /var/log/apache2/error.log
Machine : serveur web www

Résultat obtenu :

Apache démarre correctement

Aucune erreur fatale n’est signalée

Déduction :

Apache fonctionne

La configuration est valide

Le problème ne provient ni d’un module manquant ni d’un crash du service









<img width="807" height="590" alt="image" src="https://github.com/user-attachments/assets/45b9dafd-8f93-4574-b048-adbaa37c5b3b" />


<img width="642" height="116" alt="image" src="https://github.com/user-attachments/assets/e4b070fd-35d0-4821-aaa4-67317fafddaa" />
