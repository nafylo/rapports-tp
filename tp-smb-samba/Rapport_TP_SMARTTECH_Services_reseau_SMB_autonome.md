# Rapport de TP : Services réseau et partage de fichiers SMB/Samba

**PME SMARTTECH (domaine glsi.lan)**

## 1. Objectif et résumé

Ce TP intègre les services déjà installés (DHCP Kea, DNS, SSH, RDP, noVNC) autour d'un nouveau service de partage de fichiers SMB/Samba. Il automatise la création des utilisateurs, groupes et dossiers à partir d'un fichier YAML, et prouve par des tests automatisés que l'ensemble fonctionne.

**Résultat des tests automatisés** : TOUT EST OK, code retour 0.

<img src="images/media/image1.png" style="width:6.5in;height:3.74236in" />

------------------------------------------------------------------------

## 2. Architecture

### 2.1 Machines

| Machine | Rôle | Système | Réseau |
|----|----|----|----|
| srv | Serveur : DHCP, DNS, SSH, RDP, noVNC, Samba | Ubuntu | ens33 en pont (Internet), ens37 hôte uniquement (172.16.242.10) |
| cli-linux | Client Linux, lance les tests | Ubuntu | une carte hôte uniquement, 172.16.242.50 (DHCP, réservation) |
| PC-WIN | VM Windows : partage Direction | Windows 11 | une carte hôte uniquement, 172.16.242.20 (DHCP, réservation) |

### 2.2 Plan d'adressage

| Élément | Valeur |
|----|----|
| Réseau du TP | 172.16.242.0/24 (réseau hôte uniquement de VMware) |
| Interface hôte de la machine physique | 172.16.242.1 |
| srv | 172.16.242.10 |
| PC-WIN | 172.16.242.20 (réservation Kea) |
| cli-linux | 172.16.242.50 (réservation Kea) |
| Pool dynamique | 172.16.242.100 à 172.16.242.200 |
| DNS distribué | 172.16.242.10 |
| Domaine | glsi.lan |
| Zone inverse | 242.16.172.in-addr.arpa |

**Justification des écarts avec l'énoncé.**

- Le sous-réseau 192.168.56.0/24 de l'énoncé n'est pas celui que VMware attribue au réseau hôte uniquement : le réseau 172.16.242.0/24 a été conservé et tous les fichiers ont été adaptés.

- L'adresse .1 est occupée par l'interface de la machine hôte sur ce réseau : PC-WIN prend donc 172.16.242.20.

Kea n'écoute jamais sur la carte en pont. Il est limité à ens37 .

------------------------------------------------------------------------

## 3. Intégration des services existants

### 3.1 DHCP (Kea)

Configuration : conf/kea-dhcp4.conf. Points clés :

- interfaces : uniquement ens37 ; type de socket raw (pour recevoir les broadcasts des clients sans adresse) ;

- réservation de 172.16.242.50 pour cli-linux (par adresse MAC) et de 172.16.242.20 pour PC-WIN ;

- options distribuées : serveur DNS 172.16.242.10, domaine et domaine de recherche glsi.lan.

<img src="images/media/image2.png" style="width:6.5in;height:3.02708in" />**Côté client** :

<img src="images/media/image3.png" style="width:6.5in;height:2.27986in" />

<img src="images/media/image4.png" style="width:6.5in;height:4.90625in" />

### 3.2 DNS (bind9)

Fichiers : conf/db.glsi.lan, conf/db.242.16.172, conf/named.conf.local, conf/named.conf.options.

| Nom                | Type  | Valeur        |
|--------------------|-------|---------------|
| srv.glsi.lan       | A     | 172.16.242.10 |
| pc-win.glsi.lan    | A     | 172.16.242.20 |
| cli-linux.glsi.lan | A     | 172.16.242.50 |
| fichiers.glsi.lan  | CNAME | srv           |
| bureau.glsi.lan    | CNAME | srv           |

La zone inverse contient les PTR correspondants. Bind n'écoute que sur 172.16.242.10 et 127.0.0.1, et n'accepte les requêtes que du réseau du TP.

<img src="images/media/image5.png" style="width:6.5in;height:2.65in" />

<img src="images/media/image6.png" style="width:6.5in;height:2.89028in" />

### 3.3 SSH par clé uniquement

Fichier : conf/sshd_config (PasswordAuthentication no, PubkeyAuthentication yes, KbdInteractiveAuthentication no). Les clés ed25519 de cli-linux et de PC-WIN sont installées dans authorized_keys.

<img src="images/media/image7.png" style="width:6.5in;height:1.20764in" />

### <img src="images/media/image8.png" style="width:6.5in;height:2.49722in" />

### 3.4 RDP et noVNC (nom bureau.glsi.lan)

État : les ports 3389 (xrdp) et 6080 (noVNC) répondent aux tests automatisés. Le serveur VNC (5901) est limité à localhost, seul websockify est exposé sur 172.16.242.10:6080.

<img src="images/media/image9.png" style="width:6.5in;height:1.17292in" />

<img src="images/media/image10.png" style="width:3.36111in;height:3.78125in" />

<img src="images/media/image11.png" style="width:6.5in;height:4.29444in" />

### 3.5 Résolution des noms sur Windows (NRPT)

Règle ciblée créée par le script smb-windows.ps1 :

Add-DnsClientNrptRule -Namespace ".glsi.lan" -NameServers "172.16.242.10"

<img src="images/media/image12.png" style="width:6.5in;height:3.85694in" />

------------------------------------------------------------------------

## 4. Partage de fichiers

### 4.1 Windows vers Linux : partage Direction sur PC-WIN

Script : scripts/smb-windows.ps1. Il crée :

- le groupe local Direction-Grp et l'utilisateur dg-win (mot de passe demandé, jamais écrit) ;

- le dossier C:\Partages\Direction avec droits NTFS (héritage coupé, Modifier pour Direction-Grp, Contrôle total pour Administrators et SYSTEM) ;

- le partage Direction (accès pour Direction-Grp, Everyone retiré) ;

- SMBv1 désactivé et signature obligatoire ;

- une règle de pare-feu limitant le port 445 au réseau du TP.

<img src="images/media/image13.png" style="width:6.5in;height:3.21042in" />

**Montage permanent sur cli-linux** : ligne de /etc/fstab, version SMB 3.1.1, identifiants dans /root/.cred-pcwin (droits 600, hors dépôt), montage par le nom pc-win.glsi.lan :

//pc-win.glsi.lan/Direction /mnt/direction cifs credentials=/root/.cred-pcwin,vers=3.1.1,uid=1000,gid=1000,file_mode=0660,dir_mode=0770,\_netdev,x-systemd.automount,nofail 0 0

### <img src="images/media/image14.png" style="width:6.5in;height:1.19236in" />4.2 Linux vers Windows : Samba sur srv

Fichier généré par scripts/provision.py : conf/smb.conf.

| Paramètre | Valeur |
|----|----|
| Interfaces | 127.0.0.1 et 172.16.242.10 (ens37), bind interfaces only = yes |
| Accès réseau | hosts allow limité à 172.16.242.0/24 |
| Protocole | server min protocol = SMB3 |
| Signature | server signing = mandatory |
| Invité | map to guest = never, restrict anonymous = 2, guest ok = no |
| Chiffrement | smb encrypt = required sur le partage direction |
| NetBIOS | désactivé (port 139 fermé) |

<img src="images/media/image15.png" style="width:6.5in;height:4.85069in" />

### 4.3 Matrice des droits

Source de vérité : spec/matrice-droits.yaml.

| Utilisateur | Groupes | projets | direction | home |
|----|----|----|----|----|
| bouki | glsi | lecture + écriture | aucun | son home (rw) |
| toto | glsi | lecture seule | aucun | son home (rw) |
| dg | glsi, direction | lecture + écriture | lecture + écriture (chiffré) | son home (rw) |

Les homes sont privés : aucun utilisateur n'accède au home d'un autre.

<img src="images/media/image16.png" style="width:6.5in;height:3.01181in" />

------------------------------------------------------------------------

## 5. Automatisation

### 5.1 Script de provisionnement (scripts/provision.py)

Il lit le YAML puis, pour chaque élément, teste l'état existant avant d'agir :

1.  crée les groupes absents ;

2.  crée les utilisateurs absents et met à jour leurs groupes ;

3.  crée les comptes Samba absents (mot de passe demandé via getpass ou variable SMB_PASS\_\<USER\>, jamais dans le dépôt) ;

4.  crée les dossiers des partages avec le bon groupe et le mode 2770 ;

5.  génère smb.conf depuis le YAML, le valide avec testparm et ne redémarre smbd que si le contenu a changé.

**Idempotence** : la deuxième exécution ne crée rien, ne redemande aucun mot de passe et affiche smb.conf inchange.

### <img src="images/media/image17.png" style="width:6.5in;height:1.57708in" />5.2 Scripts PowerShell

- scripts/smb-windows.ps1 : configure le partage Windows (relançable sans erreur).

- scripts/reset-windows.ps1 : supprime le partage, l'utilisateur, le groupe, le dossier, la règle de pare-feu et la règle NRPT.

## 6. Tests automatisés

Une seule commande depuis cli-linux : ./scripts/tests.sh. Le script Python lit le YAML et génère un test pour chaque couple (utilisateur, partage). Les mots de passe sont fournis par variables d'environnement ou saisie masquée, jamais en argument de commande.

| Catégorie | Contrôles |
|----|----|
| DHCP | adresse .50, DNS reçu, domaine reçu |
| DNS | srv, pc-win, cli-linux, fichiers, bureau et les trois résolutions inverses |
| SSH | connexion par clé réussie, mot de passe refusé |
| Ports | 22, 445, 3389, 6080 ouverts ; 139 et 5901 fermés |
| Matrice | une ligne par droit du YAML (lecture, écriture, refus), refus croisé des homes |
| Invité | liste anonyme refusée, accès sans compte refusé, compte guest refusé |
| Protocole / chiffrement | SMB1 refusé, direction accessible, smb encrypt = required présent sur direction |
| Montage Windows | /mnt/direction monté, écriture possible |

<img src="images/media/image18.png" style="width:5.06944in;height:3.63889in" />

<img src="images/media/image19.png" style="width:6.5in;height:4.58819in" />

<img src="images/media/image20.png" style="width:6.5in;height:3.74236in" />

### 6.1 Validation des tests : ils peuvent échouer

Un test n'a de valeur que s'il passe en FAIL quand on casse la fonctionnalité. Premier constat : lors des essais, le test a bien échoué (NT_STATUS_LOGON_FAILURE pour dg avec un mauvais mot de passe, 7 puis 4 puis 2 échecs réels avant correction), ce qui montre qu'il détecte les pannes.

------------------------------------------------------------------------

## 7. Sécurité et preuve du chiffrement

### 7.1 Mesures

- SMB3 minimum, signature obligatoire, SMBv1 désactivé (serveur Samba et Windows) ;

- aucun accès invité, accès anonyme restreint ;

- chiffrement exigé sur direction ;

- Samba et Kea limités à ens37, hosts allow limité au réseau du TP ;

- pare-feu ufw ouvrant 22, 53, 67, 445 (et 3389, 6080 pour le bureau) uniquement sur ens37 ;

- identifiants Windows stockés en 600, hors dépôt.

### 7.2 Capture réseau avant/après

Méthode : tcpdump -i ens37 -w fichier.pcap port 445 sur srv pendant l'envoi d'un fichier contenant un texte repérable, puis grep -a -c sur la capture.

- « Après » (partage direction, chiffrement exigé) : le texte SECRET-APRES est envoyé, la recherche dans apres.pcap donne 0.

- « Avant » : en SMB 3.1.1, le client chiffre souvent de lui-même, même sur un partage non chiffré : la première capture (avant2.pcap) ne contenait pas non plus le texte. Pour obtenir un « avant » lisible, il faut abaisser temporairement server min protocol à SMB2 et utiliser un client limité à SMB 2.1, qui ne sait pas chiffrer. La configuration stricte est ensuite restaurée avec provision.py.

<img src="images/media/image21.png" style="width:6.5in;height:1.75417in" />

------------------------------------------------------------------------

## 8. Difficultés rencontrées et solutions

| Problème | Cause | Solution |
|----|----|----|
| cli-linux n'obtient pas d'IP | Kea chargeait la configuration d'exemple et n'avait aucune interface | réécriture complète de kea-dhcp4.conf avec ens37 |
| Kea muet en mode udp | broadcasts DHCP non reçus | dhcp-socket-type = raw |
| Échec de kea-dhcp4 -t | une ligne de commande collée dans le fichier JSON | suppression de la ligne parasite |
| Paquets bind9 refusés | Hash Sum mismatch sur le miroir apt | changement de miroir |
| NT_STATUS_LOGON_FAILURE | mots de passe Samba et Windows mal saisis | smbpasswd, Set-LocalUser, test manuel avec smbclient |
| mount error(13) | identifiants de /root/.cred-pcwin erronés | fichier recréé avec saisie masquée |
| Test de chiffrement faux | sudo -n distant et option smbclient inexistante | test refait sur la configuration lue par testparm |
| « Avant » illisible | le client SMB 3.1.1 chiffre spontanément | client limité à SMB 2.1 pour la démonstration uniquement |

------------------------------------------------------------------------

------------------------------------------------------------------------

## 10. Conclusion

Les services DHCP, DNS, SSH et SMB fonctionnent ensemble sur le réseau 172.16.242.0/24, avec Samba et Kea limités à l'interface hôte uniquement. Le provisionnement est automatisé et idempotent, et les tests générés depuis le YAML valident les droits, le refus d'accès invité, le protocole et le montage Windows. Restent à finaliser : la preuve tcpdump « avant », la validation des tests par pannes volontaires, la démonstration RDP/noVNC et la remise en état de PC-WIN avec reset-windows.ps1.

------------------------------------------------------------------------
