# < Titre du travail >
Auteur(s) :  
Date :  
Usage des IAGs :  


## 1. Bug Report
Symptôme : Les employés savent consulter leurs emails via mutt, mais n'arrivent pas à en envoyer.

Il doit donc contenir les informations suivantes :

Description du système sur lequel le bug s'est produit (quel OS dans quelle version, quel logiciel dans quelle version, etc.).
Les circonstances dans lesquelles le bug s'est produit (quelles étapes pour arriver au bug? Quels inputs?)
Le bug observé : description du résultat obtenu par rapport au résultat normalement attendu.




Je commence par voir si le serveur mail pssede bien une addresse IP avec la commande ip a
<img width="1082" height="309" alt="image" src="https://github.com/user-attachments/assets/223f134a-51a2-400f-ac30-f817029b4d25" />

Je fais un ping au serveur mail pour voir s'il est accessible depuis la direction 
<img width="820" height="246" alt="image" src="https://github.com/user-attachments/assets/d98878c7-7758-4165-b9b6-2889534fcc4a" />

Je regarde si le serveur smtp tourne sur le port 25 grace a la commande netstat -nltp
<img width="987" height="143" alt="image" src="https://github.com/user-attachments/assets/b9da0f69-3ff9-4395-8118-00737c7861e4" /

Je vais cree deux utilisateur sur le post direction pour pouvoir faire l'echange mail entre les deux.
<img width="584" height="448" alt="image" src="https://github.com/user-attachments/assets/fa6ef0bd-717f-4b12-932b-b37e1d08ac4b" />
<img width="651" height="380" alt="image" src="https://github.com/user-attachments/assets/b7ad0b2b-59c3-4e00-bf4f-cc137d434a33" />

J'essaie d'ecrire un mail a atelier depuis le post directeur  
<img width="773" height="304" alt="image" src="https://github.com/user-attachments/assets/31a26e88-e49c-4a45-82d3-b888a4c26ece" />


1️⃣ Ce que signifient ces erreurs
554 5.7.1 <atelier@woodytoys.lab>: Recipient address rejected: Access denied


Postfix ne reconnaît pas l’adresse comme un destinataire valide

Même si le compte atelier existe sur la machine, il faut que Postfix considère le domaine comme “local” (dans mydestination) ou qu’il sache rediriger correctement.



Hypothèse : Postfix rejette le mail car le destinataire n’est pas reconnu comme valide.

Cause possible : mydestination ne contient pas le domaine woodytoys.lab

Cause possible : le compte utilisateur n’existe pas localement

Cause possible : firewall / restriction réseau







## 2. Collecte des symptômes
Après la description du bug vient la phase d'enquête. Vous devez récolter un maximum d'indices pour faire la lumière sur le problème rencontré. Pour cela, à vous d'utiliser les bons outils !

Dans ce rapport, pour chaque outil utilisé :

Nommez-le
Indiquez sur quelle machine (ou lien) vous l'utilisez, et avec quels paramètres
Indiquez quel serait le résultat que vous obtiendriez en situation normale (= output attendu)
Donnez l'output obtenu (screenshot ou output textuel selon les circonstances)
Indiquez ce que vous déduisez de cet output (comparaison output attendu/output obtenu + analyse)
Liste des outils :
Dans le cadre de ce cours, vous devez autant que possible utiliser systématiquement :

Wireshark,
netstat,
les logs du/des services concernés
Selon les cas, vous pourriez aussi utiliser :

ping,
traceroute,
ip a,
dig/nslookup,
affichage de fichiers systèmes,
nmap, ...
Note : Au stade actuel, vous ne devez toujours pas aller examiner les fichiers de configuration. Ce sont vos déductions qui vous indiqueront où regarder dans les configs.

## 3. Identification et description du problème
Sur base de vos indices, vous devriez à présent arriver à comprendre le problème.

Décrivez et expliquez, sur base d'une synthèse des indices récoltés et des conclusions que vous en avez tiré, une hypothèse expliquant le bug observé. Il doit y avoir un lien clair entre les indices et l'hypothèse.
Exemple fictif et non technique :

Mon "bug" est la disparition du chocolat de l'armoire à friandise alors qu'il y avait une tablette complète une heure plus tôt.
J'investigue et récolte un indice : mon fils a du chocolat sur le visage
Hypothèse : mon fils a mangé le chocolat.
Ici, le lien entre l'indice observé et l'hypothèse est assez évident.
Votre hypothèse devrait vous indiquer une erreur probable dans les configurations. Allez à présent vérifier dans les fichiers de configuration si elle est correcte.
## 4. Proposition de solution
Une fois le problème identifié, il faut le corriger.

Expliquez les changements effectués pour rétablir l'état attendu du système.
Validez votre résolution :
donnez les commandes à utiliser pour prouver que le bug est résolu.
montrer une preuve (screenshot) que c'est bien le cas