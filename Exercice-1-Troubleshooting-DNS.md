# Exercice 1 Troubleshooting DNS

Nom : Nsenda Jérémie 
Date : Samedi 22/11/2025

## Bug Report

Le directeur se plaint de problèmes de connexion Internet ou d'accès aux services de l'entreprise. Quand j'essaie de faire un ping vers un nom de domaine, cela ne fonctionne pas, le ping ne fonctionne qu'avec des adresses IP.
 
<img width="784" height="269" alt="Capture d&#39;écran 2025-11-22 121905" src="https://github.com/user-attachments/assets/92abbbbb-28ec-44d9-b354-7570c1cb58f0" />

## Collecte des symptômes

Afin de résoudre le problème qui dérange notre réseau, je compte utiliser les outils et commandes ci-dessous :

1. netstat -nlput | grep named

  -Machine : Resolver et SOA.

  -Objectif : Vérifier que le service DNS (named) écoute bien sur le port 53 en TCP et UDP.

  -Output attendu :

    udp  0  0 0.0.0.0:53  0.0.0.0:*  PID/named
    tcp  0  0 0.0.0.0:53  0.0.0.0:*  PID/named


  -Output obtenu : (à remplir)

  -Analyse / déduction :








> 