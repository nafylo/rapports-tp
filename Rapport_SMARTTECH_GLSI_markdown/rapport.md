# PROJET DE MI-PARCOURS – SERVICES RÉSEAUX

L3 GLSI – Année universitaire 2026–2027

**Étude de cas : SMARTTECH INFORMATIQUE**

Étudiantes : Nafissatou Lo et Awa Cheikh Ndiaye

Enseignant : Dr Keba GUEYE

# 1. Architecture et inventaire

Avant toute modification, nous avons relevé le système, les interfaces, les adresses et le DNS de chaque machine. Ce diagnostic sert de point de départ pour comparer la configuration existante au plan demandé.

Un serveur Ubuntu héberge Kea, BIND9, OpenSSH, xrdp, TigerVNC, noVNC et Samba. Les machines, réparties sur deux PC, sont reliées par un réseau virtuel privé ZeroTier (192.168.50.0/24).

Schéma logique : \[srv-glsi .10\] — ZeroTier — \[cli-linux .50\] / \[cli-linux2 .51\] / \[pcdirection .60\]

| **Machine**                                   | **Système**    | **Adresse**                 | **Rôle**          |
|-----------------------------------------------|----------------|-----------------------------|-------------------|
| srv-glsi (nom d’hôte affiché : swagck-ubuntu) | Ubuntu 22.04   | 192.168.50.10 (statique)    | Serveur           |
| cli-linux                                     | Linux          | 192.168.50.50 (réservation) | Client            |
| cli-linux2                                    | Ubuntu 22.04   | 192.168.50.51 (réservation) | Client            |
| pcdirection                                   | Windows 10 Pro | 192.168.50.60 (réservation) | Client, cible RDP |

![Capture](images/capture01.png)

*Figure 1 – Diagnostic initial du serveur*

# 2. Plan d’adressage et noms DNS

Le serveur garde une adresse fixe pour rester joignable. Les clients reçoivent la leur par DHCP, avec une réservation par adresse MAC pour qu’elle ne change pas. Plusieurs noms pointent vers le serveur : un nom par service ou par partage.

| **Paramètre**         | **Valeur**                      |
|-----------------------|---------------------------------|
| Réseau / masque       | 192.168.50.0/24 – 255.255.255.0 |
| Passerelle distribuée | 192.168.50.1                    |
| DNS / domaine         | 192.168.50.10 / glsi.local      |
| Plage DHCP            | 192.168.50.100 – 192.168.50.200 |

| **FQDN**                                                                          | **Adresse**     |
|-----------------------------------------------------------------------------------|-----------------|
| srv-glsi, dns, dhcp, fichiers, projets, comptabilite, administratif (.glsi.local) | 192.168.50.10   |
| cli-linux / cli-linux2 / pcdirection (.glsi.local)                                | .50 / .51 / .60 |

# 3. DHCP (Kea)

La configuration définit l’interface d’écoute ZeroTier, le sous-réseau, la plage, les options (DNS, domaine, passerelle) et les réservations par adresse MAC. La capture montre la première version : les MAC des réservations ont ensuite été corrigées avec celles des cartes ZeroTier (cli-linux2 : 16:b6:33:d2:c5:16). La réservation de cli-linux reste à vérifier.

![Capture](images/capture02.png)

*Figure 2 – Configuration Kea (version initiale)*

![Capture](images/capture03.png)

*Figure 3 – Client Windows : bail dynamique dans la plage (.100)*

![Capture](images/capture04.png)

*Figure 4 – Client Windows : adresse réservée .60*

![Capture](images/capture05.png)

*Figure 5 – Client Linux : adresse réservée .51*

Adresse statique : fixée sur la machine. Adresse dynamique : prêtée par le serveur DHCP pour une durée limitée. Le DNS interne est distribué par DHCP pour que chaque client résolve glsi.local sans réglage manuel. Un serveur DHCP non autorisé peut distribuer une fausse passerelle ou un faux DNS, détourner le trafic ou couper le réseau.

# 4. DNS (BIND9)

BIND9 permet d’utiliser des noms à la place des adresses IP. Après chaque modification, la syntaxe est contrôlée avec named-checkconf et named-checkzone avant de recharger le service.

La zone directe associe les noms aux adresses (enregistrements A). La zone inverse associe les adresses aux noms (enregistrements PTR).

![Capture](images/capture06.png)

*Figure 6 – Déclaration des deux zones*

![Capture](images/capture07.png)

*Figure 7 – Zone directe*

![Capture](images/capture08.png)

*Figure 8 – Zone inverse*

![Capture](images/capture09.png)

*Figure 9 – Vérification de la zone directe*

![Capture](images/capture10.png)

*Figure 10 – Résolution inverse : 192.168.50.10 donne srv-glsi.glsi.local*

![Capture](images/capture11.png)

*Figure 11 – Résolution et port 445 testés depuis Windows*

# 5. Accès à distance

SSH donne un accès en ligne de commande chiffré, RDP le contrôle d’un bureau Windows, et VNC un bureau graphique Linux. noVNC permet d’utiliser ce bureau VNC depuis un simple navigateur, sans installer de client.

| **Service**        | **Accès par FQDN**                       | **Résultat**                       |
|--------------------|------------------------------------------|------------------------------------|
| SSH (22)           | admin_glsi@srv-glsi.glsi.local           | Réussi (Linux et Windows), par clé |
| RDP (3389)         | pcdirection.glsi.local                   | Réussi                             |
| VNC / noVNC (6080) | http://srv-glsi.glsi.local:6080/vnc.html | Réussi par noVNC                   |

![Capture](images/capture12.png)

*Figure 12 – SSH depuis Windows*

![Capture](images/capture13.png)

*Figure 13 – SSH depuis Linux*

![Capture](images/capture14.png)

*Figure 14 – Droits du compte et journal d’authentification*

![Capture](images/capture15.png)

*Figure 15 – Bureau Windows ouvert par RDP depuis Linux*

![Capture](images/capture16.png)

*Figure 16 – Bureau distant par noVNC*

Sécurité : SSH par clé ; RDP limité à un utilisateur autorisé ; VNC n’écoute qu’en local (127.0.0.1:5902). noVNC est en HTTP, sans chiffrement : à réserver au réseau privé.

# 6. Utilisateurs, groupes et permissions

| **Groupe**     | **Comptes**          | **Partage**   | **Droits prévus**      |
|----------------|----------------------|---------------|------------------------|
| direction      | dir01, dir02         | Direction     | Lecture/écriture       |
| developpeurs   | dev01, dev02         | Projets       | Lecture/écriture       |
| comptabilite   | compta01, compta02   | Comptabilite  | Lecture/écriture       |
| administration | admin01, admin02     | Administratif | Lecture/écriture       |
| support        | support01, support02 | Projets       | Lecture                |
| collaborateurs | tous                 | Commun        | Selon la règle définie |

Les permissions Linux contrôlent l’accès aux fichiers sur le disque ; Samba ajoute ses propres règles (valid users, write list). L’accès effectif doit respecter les deux.

![Capture](images/capture17.png)

*Figure 17 – Création des comptes*

![Capture](images/capture18.png)

*Figure 18 – Comptes Samba*

![Capture](images/capture19.png)

*Figure 19 – Arborescence et propriétaires*

![Capture](images/capture20.png)

*Figure 20 – ACL et droits des répertoires (avant correction de Projets)*

# 7. Configuration Samba

Samba partage les répertoires du serveur avec Windows et Linux par le protocole SMB. La commande testparm vérifie la syntaxe du fichier smb.conf, mais pas les droits sur les dossiers.

Chaque partage définit son chemin, les groupes autorisés (valid users), l’écriture (read only, write list) et les masques de création.

![Capture](images/capture21.png)

*Figure 21 – Extrait de smb.conf*

![Capture](images/capture22.png)

*Figure 22 – Résultat de testparm*

# 8. Accès aux partages depuis Windows et Linux

Sous Windows, le partage Projets est connecté au lecteur P: ; sous Linux, il est monté dans /mnt/projets. Un fichier créé d’un côté est visible de l’autre, car les deux systèmes accèdent au même dossier du serveur. Le refus sur Comptabilite montre que dev01 ne peut pas accéder aux données d’un autre service.

![Capture](images/capture23.png)

*Figure 23 – Lecteur P: et liste des partages (Windows)*

![Capture](images/capture24.png)

*Figure 24 – dev01 refusé sur Comptabilite*

![Capture](images/capture25.png)

*Figure 25 – Montage CIFS en SMB 3.1.1 et écriture (Linux)*

![Capture](images/capture26.png)

*Figure 26 – Fichiers des deux systèmes visibles sous Windows*

La version 3.0 était refusée (erreur 95), le serveur imposant SMB3 : nous avons utilisé 3.1.1.

# 9. Montage persistant

Un montage fait avec la commande mount disparaît au redémarrage. La ligne dans /etc/fstab le rétablit automatiquement. Il dépend aussi du DNS, d’où le service ajouté pour configurer la résolution au démarrage.

Ligne fstab : //projets.glsi.local/Projets /mnt/projets cifs credentials=/root/.smbcredentials,vers=3.1.1,uid=1000,gid=1000,\_netdev,nofail,x-systemd.automount 0 0

credentials : identifiants dans un fichier protégé (600) ; vers : version SMB ; \_netdev : attendre le réseau ; nofail : ne pas bloquer le démarrage ; x-systemd.automount : monter au premier accès.

![Capture](images/capture27.png)

*Figure 27 – Service rendant le DNS permanent*

![Capture](images/capture28.png)

*Figure 28 – Partage monté automatiquement après redémarrage*

# 10. Matrice de contrôle d’accès (résultats mesurés)

Chaque compte représentatif a été testé sur les cinq partages, en lecture (liste des fichiers) et en écriture (création d’un fichier). Le tableau reprend les résultats réellement obtenus.

| **Compte** | **Direction** | **Projets**      | **Comptabilite** | **Administratif** | **Commun**    |
|------------|---------------|------------------|------------------|-------------------|---------------|
| dir01      | Lecture seule | Lecture seule    | Refusé           | Lecture seule     | Lecture seule |
| dev01      | Refusé        | Lecture/écriture | Refusé           | Refusé            | Lecture seule |
| compta01   | Refusé        | Refusé           | Refusé           | Refusé            | Refusé        |
| admin01    | Refusé        | Refusé           | Refusé           | Lecture seule     | Lecture seule |
| support01  | Refusé        | Lecture seule    | Refusé           | Refusé            | Lecture seule |

![Capture](images/capture29.png)

*Figure 29 – Test automatisé de la matrice*

Écarts constatés : l’écriture est refusée sur Direction, Comptabilite, Administratif et Commun, et compta01 n’accède à aucun partage. La matrice n’est donc pas encore conforme. Pistes : droits Linux des répertoires (755 sans écriture de groupe) et mot de passe Samba de compta01.

# 11. Scénario : arrivée d’un développeur

DHCP fournit l’adresse et le DNS ; le DNS traduit le nom ; le client contacte le service (22 ou 445) ; le serveur authentifie le compte puis applique les droits.

![Capture](images/capture30.png)

*Figure 30 – Adresse, résolution DNS et session SSH de dev01*

![Capture](images/capture31.png)

*Figure 31 – Fichier créé depuis Windows*

![Capture](images/capture32.png)

*Figure 32 – Fichier lu sous Linux et refus sur Comptabilite*

# 12. Fiches d’incidents

Pour chaque incident, nous avons suivi la même méthode : observer le symptôme, vérifier du réseau vers le service, identifier la cause, corriger puis retester. Les incidents marqués « provoqué » ont été créés volontairement pour s’entraîner au diagnostic.

## 12.1 Pas d’adresse DHCP (provoqué)

| **Rubrique**  | **Description**                         |
|---------------|-----------------------------------------|
| Symptôme      | Le client perd son adresse IPv4         |
| Vérifications | ip -br a, journal networkd, état de Kea |
| Cause         | Service Kea arrêté                      |
| Correction    | Redémarrage de Kea                      |
| Validation    | Adresse .51 retrouvée                   |

![Capture](images/capture33.png)

*Figure 33 – Avant*

![Capture](images/capture34.png)

*Figure 34 – Après*

## 12.2 Nom DNS non résolu

| **Rubrique**  | **Description**                                                |
|---------------|----------------------------------------------------------------|
| Symptôme      | Le ping par IP passe, pas par nom                              |
| Vérifications | resolvectl, dig                                                |
| Cause         | Le client n’utilisait pas le DNS interne (et mDNS pour .local) |
| Correction    | DNS et domaine réglés sur l’interface                          |
| Validation    | Le nom se résout                                               |

![Capture](images/capture35.png)

*Figure 35 – Avant*

![Capture](images/capture30.png)

*Figure 36 – Après*

## 12.3 SSH refusé (provoqué)

| **Rubrique**  | **Description**                |
|---------------|--------------------------------|
| Symptôme      | Connection refused             |
| Vérifications | systemctl status, ss, auth.log |
| Cause         | Service SSH arrêté             |
| Correction    | systemctl start ssh            |
| Validation    | Connexion rétablie             |

![Capture](images/capture36.png)

*Figure 37 – Avant*

![Capture](images/capture37.png)

*Figure 38 – Après*

## 12.4 RDP en échec

| **Rubrique**  | **Description**                                |
|---------------|------------------------------------------------|
| Symptôme      | No route to host sur 3389                      |
| Vérifications | nc, état TermService, ZeroTier                 |
| Cause         | Liaison ZeroTier interrompue entre les clients |
| Correction    | Redémarrage de ZeroTier                        |
| Validation    | Port 3389 joignable                            |

![Capture](images/capture38.png)

*Figure 39 – Après*

## 12.5 noVNC inaccessible (provoqué)

| **Rubrique**  | **Description**                      |
|---------------|--------------------------------------|
| Symptôme      | La page ne répond plus               |
| Vérifications | systemctl status novnc, ss           |
| Cause         | Service noVNC arrêté                 |
| Correction    | systemctl start novnc                |
| Validation    | Port 6080 à l’écoute, bureau affiché |

![Capture](images/capture39.png)

*Figure 40 – Diagnostic et correction*

## 12.6 Partage visible mais refusé

| **Rubrique**  | **Description**                                                |
|---------------|----------------------------------------------------------------|
| Symptôme      | dir P: : accès refusé                                          |
| Vérifications | id, namei, getfacl                                             |
| Cause         | /srv/partages non traversable ; droits de Projets insuffisants |
| Correction    | chmod 755 sur /srv/partages ; 2770 et ACL sur Projets          |
| Validation    | Lecture et écriture par dev01                                  |

![Capture](images/capture40.png)

*Figure 41 – Avant*

![Capture](images/capture31.png)

*Figure 42 – Après*

## 12.7 Permission denied au montage CIFS

| **Rubrique**  | **Description**                                 |
|---------------|-------------------------------------------------|
| Symptôme      | mount error(13)                                 |
| Vérifications | Montage manuel réussi avec le même mot de passe |
| Cause         | Fichier d’identifiants mal écrit                |
| Correction    | Réécriture du fichier                           |
| Validation    | mount -a réussit                                |

![Capture](images/capture25.png)

*Figure 43 – Montage manuel avec saisie du mot de passe*

## 12.8 Montage persistant en échec

| **Rubrique**  | **Description**                                      |
|---------------|------------------------------------------------------|
| Symptôme      | No such device après redémarrage                     |
| Vérifications | ip -br a, ping                                       |
| Cause         | Adresse DHCP du client non reconfigurée au démarrage |
| Correction    | Fichier netplan pour l’interface ZeroTier            |
| Validation    | Montage présent après redémarrage                    |

![Capture](images/capture28.png)

*Figure 44 – Après*

# 13. Redémarrage à froid

Ce test vérifie que l’infrastructure repart sans intervention. Les services dépendent de l’adresse ZeroTier : s’ils démarrent avant qu’elle soit disponible, ils peuvent échouer.

Au premier essai, xrdp était en échec (trans_listen_address failed). Nous avons ajouté Restart=on-failure et rétabli les ports des sessions dans xrdp.ini. Au redémarrage suivant, les sept services étaient actifs.

![Capture](images/capture41.png)

*Figure 45 – Sept services actifs et partage monté*

# 14. Conclusion, limites et recommandations

Les clients obtiennent leurs paramètres par DHCP, utilisent les noms DNS, administrent le serveur à distance et partagent des fichiers entre Windows et Linux.

Limites : matrice d’accès non conforme pour plusieurs comptes ; liaison ZeroTier lente ; nom d’hôte du serveur non renommé ; noVNC sans HTTPS ; preuves des baux Kea à ajouter.

Recommandations : corriger les droits et refaire la matrice, activer HTTPS pour noVNC, limiter les ports par pare-feu, utiliser des mots de passe robustes et les renouveler, sauvegarder les configurations.
