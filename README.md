# Rapports de TP : Services réseaux avancés

DGI-ESP / UCAD · L3 GLSI

**Auteures :** Khadyja Camara, Nafissatou Lo

## Sommaire

1. [TP : Mise en place du protocole SSH](#tp-1--mise-en-place-du-protocole-ssh)
2. [TP : Configuration et utilisation de Remote Desktop Protocol (RDP) avec xrdp et Remmina sous Ubuntu](#tp-2--configuration-et-utilisation-de-remote-desktop-protocol-rdp-avec-xrdp-et-remmina-sous-ubuntu)
3. [TP : Configuration et utilisation de VNC (TigerVNC et XFCE) sous Ubuntu](#tp-3--configuration-et-utilisation-de-vnc-tigervnc-et-xfce-sous-ubuntu)
4. [TP : Mise en place d'un serveur DHCP avec Kea et MariaDB](#tp-4--mise-en-place-dun-serveur-dhcp-avec-kea-et-mariadb)

---

# TP 1 : Mise en place du protocole SSH

*Services réseaux avancés · Khadyja Camara, Nafissatou Lo · DGI-ESP / UCAD · L3 GLSI*

## 1. Introduction

Ce rapport décrit la configuration d'un accès SSH sécurisé entre deux machines virtuelles Ubuntu. L'objectif était d'établir une connexion chiffrée sans mot de passe, utilisant l'authentification par clés cryptographiques. Les machines ont été interconnectées grâce à un VPN (zerotier).

## 2. Architecture client-serveur

L'architecture repose sur un modèle classique où une des deux machines joue le rôle de client, et l'autre celui de serveur SSH.

## 3. Installation SSH

Sur les machines, nous avons exécuté :

```bash
sudo apt update && sudo apt install openssh-server -y
```

Pour vérifier la configuration réseau, nous avons dû d'abord installer les outils réseau :

```bash
sudo apt install net-tools
```

car nous n'avions pas le paquet net-tools qui contient la commande `ifconfig` pour connaître l'adresse IP de la machine.

![Statut du service ssh](images/ssh-01-status.png)

Ensuite, nous avons testé la connectivité depuis le serveur vers le client :

```bash
ping 10.191.196.26
```

Et depuis le client vers le serveur :

```bash
ping 10.191.196.180
```

## 4. Test de connexion SSH

Depuis le terminal client, nous avons essayé une première connexion avec la commande :

```bash
ssh martin-matin@10.191.196.180
```

La première connexion demande quand même le mot de passe.

![Première connexion SSH avec mot de passe](images/ssh-02-premiere-connexion.png)

## 5. Génération et copie des clés SSH

Sur notre serveur, nous avons généré une paire de clés avec :

```bash
ssh-keygen -t rsa
```

Il nous sera demandé d'entrer le nom du fichier où l'on veut mettre la clé ainsi qu'un passphrase. La clé sera mise dans le fichier `.ssh/id_rsa.pub` et il n'y aura pas de passphrase.

Puis nous avons copié la clé publique vers le serveur avec :

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub martin-matin@110.191.196.180
```

![Génération de la clé RSA et ssh-copy-id sur le serveur](images/ssh-03-keygen-rsa.png)

Sur le client, nous avons créé une paire de clés SSH pour pouvoir vous connecter à un serveur sans taper de mot de passe.

![Génération de la clé ed25519 sur le client](images/ssh-04-keygen-ed25519.png)

## 6. Connexion sans mot de passe

Nous avons copié la clé publique sur le serveur : maintenant, vous pouvez vous y connecter sans mot de passe.

![ssh-copy-id depuis le client](images/ssh-05-copy-id.png)

Nous avons testé à nouveau la connexion SSH avec :

```bash
ssh martin-matin@10.191.196.180
```

![Connexion SSH sans mot de passe](images/ssh-06-connexion-sans-mdp.png)

La connexion s'est établie automatiquement sans qu'on ne nous demande un mot de passe.

## 7. Conclusion

L'ensemble de la configuration a été réalisé avec succès. L'accès SSH sécurisé sans mot de passe est désormais opérationnel entre nos deux machines.

---

# TP 2 : Configuration et utilisation de Remote Desktop Protocol (RDP) avec xrdp et Remmina sous Ubuntu

*DGI-ESP · L3 GLSI · Services Réseaux Avancés · Nafissatou Lo*

## 1. Objectif

Ce TP a pour but de configurer et d'utiliser le protocole RDP (Remote Desktop Protocol, port TCP 3389) afin d'accéder à distance, de manière sécurisée, au bureau d'un ordinateur. Le sujet de référence décrit un serveur Windows ; dans notre cas, le serveur est une machine virtuelle Ubuntu 22.04 sur laquelle le service xrdp joue le rôle de serveur RDP, et le client est une machine Ubuntu équipée du client Remmina.

## 2. Environnement de travail

Ce TP met en jeu deux machines Ubuntu du même réseau local. Le serveur, `mediguard-virtual-machine` (10.191.196.75), tourne sous Ubuntu 22.04.5 LTS et héberge le service xrdp (version 0.9.17-2ubuntu3.1), qui reçoit les connexions RDP sur le port TCP 3389. Le client, `martin-matin` (10.191.196.180), est sous Ubuntu (jammy) et utilise Remmina 1.4.25 pour se connecter au bureau du serveur.

## 3. Partie 1 : Installation du serveur RDP (xrdp)

### 3.1 Vérification avant installation

La commande `sudo apt policy xrdp` indique que le paquet est disponible dans les dépôts (version candidate 0.9.17-2ubuntu3.1).

![sudo apt policy xrdp](images/rdp-01-apt-policy.png)

Le service est actif (`active (running)`) et écoute sur toutes les interfaces au port 3389, comme le montrent les lignes `address [0.0.0.0]` et `listening to port 3389` du journal.

![Statut du service xrdp](images/rdp-02-status-xrdp.png)

### 3.2 Pare-feu et accès des utilisateurs

Comme les règles « Bureau à distance (TCP-In) » du pare-feu Windows dans le TP de référence, le port 3389 doit être autorisé si ufw est actif. L'accès se fait avec un compte existant du serveur (ici `mediguard`).

```bash
sudo ufw allow 3389/tcp
```

## 4. Partie 2 : Installation du client Remmina

Sur la machine cliente, Remmina et son plugin RDP sont installés :

![sudo apt policy remmina](images/rdp-03-apt-policy-remmina.png)

## 5. Partie 3 : Connexion depuis le client Linux

Dans Remmina, un profil est créé avec le protocole RDP – Remote Desktop Protocol, l'adresse du serveur 10.191.196.75, puis le nom d'utilisateur et le mot de passe du compte `mediguard`.

![Profil de connexion Remmina](images/rdp-04-profil-remmina.png)

À la première connexion, Remmina affiche les détails du certificat du serveur. Il s'agit d'un certificat auto-signé (Subject et Issuer identiques : CN = ubuntu) généré par xrdp. Il est normal que le client demande de l'accepter, comme dans le TP de référence avec le serveur Windows.

![Certificat auto-signé xrdp](images/rdp-05-certificat.png)

## 6. Conclusion

Ce TP a permis d'installer un serveur RDP (xrdp) sur Ubuntu, de le joindre depuis un client Remmina et de comprendre le rôle de chaque élément : service, port TCP 3389, pare-feu, certificat et couches de sécurité. Une session a été ouverte avec succès (display 10), ce qui valide le réseau, l'authentification et la création de session.

Le diagnostic a surtout montré l'importance des journaux : le message d'erreur de Remmina est très général, alors que `/var/log/xrdp.log` a révélé précisément un problème de permissions sur la clé TLS, corrigé grâce au groupe `ssl-cert`. Enfin, le tunnel SSH offre une solution simple pour sécuriser l'accès sans exposer le port RDP.

---

# TP 3 : Configuration et utilisation de VNC (TigerVNC et XFCE) sous Ubuntu

*DGI-ESP · L3 GLSI · Services Réseaux Avancés · Nafissatou Lo*

## 1. Objectif

Ce TP a pour but de configurer un serveur VNC sur une machine Linux afin de permettre une prise de contrôle à distance du bureau, puis de sécuriser l'accès avec un tunnel SSH. Le serveur utilisé est TigerVNC avec l'environnement de bureau léger XFCE, comme dans le sujet de référence.

## 2. Environnement de travail

Le serveur `mediguard-virtual-machine` (Ubuntu 22.04) exécute TigerVNC, qui ouvre une session graphique XFCE sur l'affichage :2, accessible sur le port TCP 5902. Le client, une visionneuse VNC ou un navigateur avec noVNC, s'y connecte par le réseau local avec un mot de passe.

Le trafic VNC n'étant pas chiffré, deux options sont prévues : un tunnel SSH, qui chiffre les échanges, et noVNC avec websockify, qui permet d'accéder au bureau depuis un navigateur sans installer de logiciel.

## 3. Partie 1 : Installation et configuration du serveur VNC

### 3.1 Mise à jour de la machine

La mise à jour télécharge les listes de paquets depuis les dépôts Ubuntu jammy, ainsi que celles de dépôts tiers déjà configurés sur la machine.

```bash
sudo apt update && sudo apt upgrade -y
```

![Mise à jour de la machine](images/vnc-01-apt-update.png)

### 3.2 Installation de TigerVNC et de XFCE

La commande suivante installe le serveur VNC et l'environnement de bureau XFCE avec ses extras :

```bash
sudo apt install tigervnc-standalone-server xfce4-goodies -y
```

![Installation de TigerVNC et XFCE](images/vnc-02-install.png)

### 3.3 Initialisation du serveur VNC

Au premier lancement, TigerVNC demande un mot de passe d'accès, puis propose un mot de passe en lecture seule, accepté ici. Le serveur « mediguard-virtual-machine:2 (mediguard) » démarre sur le port 5902 pour l'affichage :2, selon la règle port = 5900 + numéro d'affichage. Les messages `mieq: warning` du journal sont de simples avertissements.

```bash
vncserver :2
```

![Initialisation du serveur VNC](images/vnc-03-vncserver.png)

### 3.4 Personnalisation du fichier xstartup

Le fichier `~/.vnc/xstartup` indique à VNC quel bureau lancer. Il est édité avec nano pour démarrer XFCE :

![Fichier xstartup dans nano](images/vnc-04-xstartup.png)

- `unset SESSION_MANAGER` et `unset DBUS_SESSION_BUS_ADDRESS` : évitent que la session VNC réutilise la session graphique locale.
- `xrdb $HOME/.Xressources` : charge les ressources X (ici avec une faute de frappe, voir section 4).
- `exec startxfce4` : lance le bureau XFCE.

## 4. Partie 2 : Difficulté rencontrée au démarrage de la session

Après modification de xstartup, le relancement de `vncserver :2` démarre bien Xtigervnc, mais la session XFCE échoue et le serveur est arrêté :

![Échec du démarrage de la session XFCE (signal 11)](images/vnc-05-erreur-signal11.png)

Le journal propose lui-même un test minimal avec xterm, ce qui permet de vérifier que VNC fonctionne indépendamment du bureau. Le fichier xstartup suivant corrige les trois problèmes identifiés :

```bash
sudo apt install dbus-x11 -y
vncserver -kill :2
nano ~/.vnc/xstartup
```

```bash
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export XDG_SESSION_TYPE=x11
[ -r $HOME/.Xresources ] && xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

```bash
chmod +x ~/.vnc/xstartup
vncserver :2
```

## 5. Partie 3 : Sécurisation et accès par navigateur (suite du TP)

Une fois la session VNC opérationnelle, les étapes suivantes du sujet s'appliquent avec le port 5902 de notre serveur.

### 5.1 Tunnel SSH

Le trafic VNC n'étant pas chiffré par défaut, il est encapsulé dans un tunnel SSH, puis le client se connecte à `localhost:5902` :

```bash
ssh -L 5902:localhost:5902 mediguard@10.191.196.75
```

### 5.2 Accès par navigateur avec noVNC

```bash
sudo apt install git python3-pip -y
cd /opt && sudo git clone https://github.com/novnc/noVNC.git
sudo pip3 install websockify
cd /opt/noVNC && ./utils/novnc_proxy --vnc localhost:5902
```

Le bureau est alors accessible à l'adresse `http://localhost:6080/vnc.html` avec un tunnel SSH :

```bash
ssh -L 6080:localhost:6080 mediguard@10.191.196.75
```

## 6. Conclusion

Ce TP a permis d'installer TigerVNC et XFCE, de créer les mots de passe VNC et de démarrer un serveur sur le port 5902. Le démarrage de la session XFCE a toutefois échoué (signal 11) : l'analyse du journal a identifié trois causes, à savoir une faute de frappe dans xstartup, un conflit sur l'affichage :2 et des variables Wayland héritées de la session GNOME, avec des corrections proposées.

Ce diagnostic montre qu'avec VNC, tout se joue dans le fichier xstartup et dans la lecture du journal de session. Une fois la session stable, le tunnel SSH et noVNC complètent la solution en chiffrant le trafic et en rendant l'accès possible depuis un simple navigateur.

---

# TP 4 : Mise en place d'un serveur DHCP avec Kea et MariaDB

*Services réseaux avancés · Nafissatou Lo*

## 1. Introduction

Ce rapport décrit la mise en place d'un serveur DHCP (IPv4) sous Ubuntu 22.04 avec Kea (kea-dhcp4), associé à une base de données MariaDB. L'objectif était d'installer et de configurer le serveur Kea pour qu'il distribue des adresses IP sur le sous-réseau 192.168.10.0/24, et de préparer la base de données `kea` qui lui sert de support de stockage.

## 2. Architecture client-serveur

L'architecture repose sur un modèle classique : une machine Ubuntu joue le rôle de serveur DHCP (service `kea-dhcp4-server`) et écoute sur l'interface réseau `ens33`. Sur la même machine, un serveur MariaDB héberge la base `kea`, à laquelle le serveur DHCP se connecte avec l'utilisateur `kea`. Les machines clientes du sous-réseau 192.168.10.0/24 obtiennent leur configuration IP auprès de ce serveur.

## 3. Installation de Kea et de MariaDB

Sur la machine serveur, nous avons installé Kea, MariaDB et l'outil d'administration de la base de Kea :

```bash
sudo apt install kea-dhcp4-server mariadb-server kea-admin -y
```

![Installation de Kea et MariaDB](images/dhcp-01-install.png)

La commande suivante permet de vérifier l'état du service :

```bash
sudo systemctl status kea-dhcp4-server
```

Le service est chargé et actif (`active (running)`), lancé avec le fichier de configuration `/etc/kea/kea-dhcp4.conf`.

![Statut du service kea-dhcp4-server](images/dhcp-02-status.png)

Pour vérifier la configuration réseau de la machine, nous avons utilisé les commandes `ip a` et `ip route`, qui affichent les interfaces (dont `ens33`) et les routes :

![Sortie de ip a et ip route](images/dhcp-03-ip-a-route.png)

## 4. Configuration de Kea

La configuration de Kea se trouve dans le dossier `/etc/kea`, qui contient les fichiers `keactrl.conf` et `kea-dhcp4.conf`. Avant toute modification, nous avons fait une copie de sauvegarde du fichier d'origine, puis nous l'avons ouvert avec l'éditeur nano (une première tentative avec la commande `nona` a échoué à cause d'une faute de frappe). Le fichier a ensuite été vidé avec `echo >` pour repartir d'une configuration propre :

```bash
su
cd /etc/kea
ls
cp kea-dhcp4.conf kea-dhcp4.conf.old
nano kea-dhcp4.conf
echo > kea-dhcp4.conf
```

![Préparation du fichier de configuration](images/dhcp-04-sauvegarde-conf.png)

Contenu du fichier `/etc/kea/kea-dhcp4.conf` :

![Contenu de kea-dhcp4.conf](images/dhcp-05-kea-dhcp4-conf.png)

Après modification, le service a été redémarré puis son statut vérifié :

```bash
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
```

Le service est de nouveau `active (running)`. Le journal contient une ligne de niveau WARN dont le message est coupé à l'écran ; le détail peut être consulté avec `journalctl -u kea-dhcp4-server`.

![Statut après redémarrage](images/dhcp-06-status-restart.png)

Nous avons ensuite validé la syntaxe du fichier avec l'option `-t` de kea-dhcp4 :

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
```

Le test confirme que le serveur écoute sur l'interface `ens33` et qu'un nouveau sous-réseau a été ajouté à la configuration : 192.168.10.0/24, avec t1 = 900, t2 = 1800 et une durée de bail (valid-lifetime) de 3600 secondes. Les backends de hôtes disponibles sont mysql et postgresql.

![Test de syntaxe kea-dhcp4 -t](images/dhcp-07-test-syntaxe.png)

## 5. Création de la base de données

### 5.1 Création de la base et de l'utilisateur

Depuis MariaDB, nous avons créé la base `kea`, puis supprimé l'utilisateur et la base pour les recréer proprement. Un utilisateur `kea` a ensuite été créé avec tous les droits sur cette base :

```sql
CREATE DATABASE kea;
DROP USER 'kea'@'localhost';
DROP DATABASE kea;
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY '<mot_de_passe>';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
exit
```

![Création de la base et de l'utilisateur](images/dhcp-08-creation-base.png)

### 5.2 Vérification de la connexion

Nous nous sommes connectés avec l'utilisateur `kea`. Une première tentative avec `mariabd` a échoué (faute de frappe), la commande correcte étant `mariadb`. La commande `SHOW DATABASES;` montre que la base `kea` existe bien :

```bash
mariadb -u kea -p
```

```sql
SHOW DATABASES;
```

![SHOW DATABASES](images/dhcp-09-show-databases.png)

### 5.3 Initialisation du schéma avec kea-admin

Le schéma de la base est initialisé avec l'outil kea-admin, qui exécute le script `dhcpdb_create.mysql`. L'initialisation se termine avec le code de retour 0 et la base est en version 12.0 :

```bash
kea-admin db-init mysql -u kea -p '<mot_de_passe>' -n kea
```

Nous avons ensuite testé la connexion avec `mariadb -u kea -p` : le premier essai a été refusé (erreur 1045, mot de passe saisi incorrect), le second a réussi.

![Initialisation du schéma avec kea-admin](images/dhcp-10-kea-admin.png)

### 5.4 Vérification des tables

Dans la base `kea`, la commande `SHOW TABLES;` affiche les tables créées par Kea (`dhcp4_audit`, `dhcp4_client_class`, `dhcp4_global_parameter`, `dhcp4_options`, `dhcp4_pool`, `dhcp4_server`, etc.) :

```sql
use kea
SHOW TABLES;
```

![SHOW TABLES](images/dhcp-11-show-tables.png)

## 6. Conclusion

L'installation de Kea et de MariaDB a été réalisée sur le serveur, le service `kea-dhcp4-server` est actif et la configuration du sous-réseau 192.168.10.0/24 est validée par le test de syntaxe. La base de données `kea` et son utilisateur ont été créés, et le schéma a été initialisé avec kea-admin, comme le confirme la présence des tables `dhcp4_*`.
