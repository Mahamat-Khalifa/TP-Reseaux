# TP : mise en place du protocole SSH

**Université Cheikh Anta Diop — École supérieure polytechnique**  
**Département Génie informatique — Services réseaux avancés**  
**Classe :** L3 GLSI A  
**Membres du groupe :** Ali Bechir Mahamat Khalifa et Aboubacar Ousman Ali Haggar  
**Date de rédaction :** 18 novembre 2026

## Introduction

Ce TP porte sur l'utilisation de SSH pour accéder à distance à une machine. Nous avons installé un serveur SSH sur Ubuntu, établi une connexion depuis Windows et configuré une authentification par clé. Nous avons ensuite utilisé des tunnels SSH pour accéder au serveur web et à une base MariaDB.

## 1. Environnement de travail

| Élément | Configuration utilisée |
| --- | --- |
| Serveur | Machine virtuelle Ubuntu sous VMware Workstation |
| Compte du serveur | `mahamat` sur la machine `ubuntu` |
| Adresse du serveur | `192.168.11.128` |
| Client | Windows, avec PowerShell et le client OpenSSH |
| Services utilisés sur le serveur | OpenSSH Server, Apache2 et MariaDB |

Les adresses et les noms ci-dessus correspondent à notre environnement de TP.

## 2. Installation du serveur SSH

Sur la machine Ubuntu, nous avons installé OpenSSH Server, puis activé et démarré le service :

```bash
sudo apt update
sudo apt install -y openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
```

Nous avons ensuite consulté l'état du service et vérifié son port d'écoute :

```bash
sudo systemctl status ssh
apt policy openssh-server
sudo ss -tlnp | grep :22
```

Le service apparaît actif et activé. La commande `ss` indique que `sshd` écoute sur le port 22, en IPv4 et en IPv6.

![État du service SSH et vérification du port 22](captures/01-serveur-ssh.jpg)

## 3. Connexion depuis Windows

Depuis PowerShell, nous avons ouvert une session sur le serveur avec le compte `mahamat` :

```powershell
ssh mahamat@192.168.11.128
```

À la première connexion, nous avons accepté l'empreinte affichée et saisi le mot de passe du compte. L'invite `mahamat@ubuntu:~$` indique que la session est ouverte sur le serveur. Dans un autre environnement, il faut vérifier l'empreinte par un canal fiable avant de l'accepter.

![Session SSH ouverte depuis Windows](captures/02-connexion-ssh.jpg)

## 4. Authentification par clé

Pour cette connexion du client vers le serveur, la clé privée reste sur le client Windows. Sa clé publique est enregistrée sur le serveur dans `~/.ssh/authorized_keys`. Ce fichier permet au serveur de reconnaître la clé présentée par le client.

### Génération de la clé

Nous avons créé une paire de clés Ed25519 sur le client :

```powershell
ssh-keygen -t ed25519
```

Les fichiers ont été créés dans `C:\Users\HP\.ssh` : `id_ed25519` est la clé privée et `id_ed25519.pub` la clé publique. Aucune phrase secrète n'a été définie pour cette clé lors du TP.

![Génération de la clé sur le client Windows](captures/03-generation-cle.jpg)

### Installation de la clé publique sur le serveur

Nous avons copié la clé publique avec `scp` :

```powershell
scp $env:USERPROFILE\.ssh\id_ed25519.pub mahamat@192.168.11.128:/home/mahamat/
```

Une première tentative avec l'adresse `192.168.1.128` a échoué par dépassement du délai de connexion. Après correction de l'adresse en `192.168.11.128`, le transfert a abouti.

![Copie de la clé publique vers le serveur](captures/04-copie-cle.jpg)

Sur le serveur, nous avons ajouté la clé au fichier des clés autorisées et vérifié les droits :

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
cat ~/id_ed25519.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
rm ~/id_ed25519.pub
cat ~/.ssh/authorized_keys
```

![Clé publique enregistrée dans authorized_keys](captures/05-cle-autorisee.jpg)

Nous avons ensuite relancé la connexion SSH depuis le client. La session s'est ouverte sans demander le mot de passe du compte distant.

![Connexion SSH avec la clé](captures/06-connexion-par-cle.jpg)

## 5. Tunnel SSH vers le serveur web

Apache2 était installé sur le serveur. Depuis Windows, nous avons ouvert un tunnel entre le port local `1025` et le port `80` du serveur :

```powershell
ssh -L 1025:127.0.0.1:80 mahamat@192.168.11.128
```

Dans cette commande, `127.0.0.1:80` désigne le service web vu depuis le serveur SSH. Tant que la connexion reste ouverte, le navigateur du client peut utiliser l'adresse `http://localhost:1025`. La page par défaut d'Apache s'est affichée.

Le sujet illustre le port local `1024` ; notre test utilise `1025`. Dans les deux cas, l'adresse saisie dans le navigateur doit correspondre au port local choisi pour le tunnel.

![Page Apache affichée par le tunnel SSH](captures/07-tunnel-web.jpg)

## 6. Tunnel SSH vers MariaDB

### Préparation de la base

Sur le serveur, nous avons installé et activé MariaDB :

```bash
sudo apt install -y mariadb-server
sudo systemctl enable --now mariadb
sudo mysql
```

Nous avons créé une base nommée `tp_ssh` et un compte `tpuser` disposant des droits sur cette base. Le mot de passe du compte n'est pas reproduit dans ce rapport. La commande `SHOW DATABASES` a permis de vérifier la présence de la base sur le serveur.

![Vérification de la base tp_ssh sur le serveur](captures/08-base-mariadb.jpg)

### Ouverture du tunnel et connexion

Depuis le client, nous avons ouvert un second tunnel :

```powershell
ssh -L 3307:127.0.0.1:3306 mahamat@192.168.11.128
```

Le port `3307` est local au client ; il est relié au port `3306` de MariaDB vu depuis le serveur. Dans une autre fenêtre PowerShell, le test suivant a indiqué que le port local répondait :

```powershell
Test-NetConnection 127.0.0.1 -Port 3307
```

Ce test TCP ne suffit pas, à lui seul, à vérifier l'accès à la base. Nous avons donc utilisé le client MySQL pour ouvrir une session applicative :

```powershell
mysql -h 127.0.0.1 -P 3307 -u tpuser -p
```

La capture ci-dessous montre la connexion de `tpuser` et une requête exécutée dans MariaDB. Une tentative précédente sur le port `3307` depuis le serveur avait échoué : ce port avait été ouvert sur le client, et non sur le serveur.

![Connexion MariaDB depuis le client par le tunnel](captures/09-tunnel-mariadb.jpg)

## Conclusion

Ce TP nous a permis de mettre en place une connexion SSH entre Windows et Ubuntu, puis de remplacer le mot de passe du compte distant par une authentification à clé. Nous avons aussi utilisé deux tunnels pour accéder à Apache et à MariaDB depuis le client. Ces essais nous ont aidés à comprendre le rôle des ports locaux et à distinguer la présence d'un port ouvert d'une connexion réussie au service lui-même.
