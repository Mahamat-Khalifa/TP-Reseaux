# TP : configuration et utilisation de VNC et noVNC

**Université Cheikh Anta Diop - École supérieure polytechnique**  
**Département Génie informatique - Services réseaux avancés**  
**Classe :** L3 GLSI A  
**Membres du groupe :** Ali Bechir Mahamat Khalifa et Aboubacar Ousman Ali Haggar  
**Date de rédaction :** 3 décembre 2026

## Introduction

L'objectif de ce TP est d'accéder à distance à un bureau Linux, d'abord avec un client VNC, puis depuis un navigateur avec noVNC. Nous avons utilisé TigerVNC et un environnement XFCE sur une machine virtuelle Ubuntu. Nous avons aussi préparé des tunnels SSH pour ces accès.

Ce rapport distingue les résultats visibles sur les captures des vérifications qui restent à effectuer. La date ci-dessus est celle de rédaction : les captures ont été prises lors des manipulations précédentes.

## 1. Environnement

| Élément | Configuration observée |
| --- | --- |
| Serveur | Ubuntu dans une machine virtuelle VMware Workstation |
| Compte du serveur | `mahamat` sur la machine `ubuntu` |
| Adresse du serveur | `192.168.11.128` |
| Machine cliente | Windows avec PowerShell, RealVNC Viewer et un navigateur web |
| Bureau distant | XFCE et serveur TigerVNC |
| Session VNC observée | Affichage `:2`, associé au port TCP `5902` |
| Accès web noVNC | Proxy WebSocket sur le port `6080` |

Les adresses indiquées correspondent à notre réseau de TP. Dans le sujet, les exemples utilisent l'affichage `:1` et le port `5901` ; notre session observée utilise `:2` et `5902`.

## 2. Mise en place du serveur VNC

### Installation de TigerVNC et de XFCE

La première capture montre les paquets `tigervnc-standalone-server` et `tigervnc-common` en cours d'installation. La seconde montre des paquets et dépendances de XFCE. La fin de chaque installation n'est pas visible sur ces deux captures, mais une session VNC et un bureau XFCE apparaissent dans les étapes suivantes.

![Installation des paquets TigerVNC](captures/05-installation-tigervnc.jpg)

![Paquets de l'environnement XFCE](captures/06-installation-xfce.jpg)

### Initialisation et configuration

Lors du lancement suivant sur Ubuntu, TigerVNC demande un mot de passe pour la session et propose également un mot de passe en lecture seule :

```bash
tigervncserver -v
```

La sortie affichée indique ensuite la création de la session `ubuntu:2 (mahamat)` sur le port `5902`. Les mots de passe saisis ne sont pas visibles sur la capture.

![Démarrage d'une session TigerVNC](captures/07-demarrage-session-vnc.jpg)

Une autre capture montre l'utilisation de `tigervncpasswd` et le contenu du fichier `~/.vnc/config` :

```text
session=xfce
localhost=yes
geometry=1920x1080
depth=24
```

Cette configuration indique notamment XFCE et une résolution de 1920 × 1080. Le sujet propose un fichier `~/.vnc/xstartup` ; les captures disponibles montrent ici le fichier `config`, sans montrer l'édition ni le redémarrage demandé après modification de `xstartup`.

![Configuration affichée pour la session VNC](captures/08-configuration-vnc.jpg)

## 3. Connexion avec RealVNC Viewer

Depuis Windows, nous avons utilisé RealVNC Viewer pour accéder à la session `ubuntu:2`. L'application affiche le bureau XFCE et un terminal dans lequel la commande `whoami` renvoie `mahamat`. Cela montre que la session graphique distante a bien été ouverte.

![Session XFCE ouverte dans RealVNC Viewer](captures/03-session-realvnc.jpg)

La page d'accueil du client conserve également l'adresse `192.168.11.128:2` parmi les appareils récents :

![Appareil récent dans RealVNC Viewer](captures/04-accueil-realvnc.jpg)

### Test réseau et tunnel SSH

Dans PowerShell, le test suivant a indiqué que le port VNC du serveur répondait :

```powershell
Test-NetConnection 192.168.11.128 -Port 5902
```

Le résultat `TcpTestSucceeded : True` confirme une connexion TCP directe à cette adresse à ce moment-là. La commande suivante a ensuite été lancée depuis le client pour préparer un tunnel SSH :

```powershell
ssh -L 5902:localhost:5902 mahamat@192.168.11.128
```

![Test TCP du port 5902 et commande de tunnel SSH](captures/02-test-et-tunnel-vnc.jpg)

Pour utiliser ce tunnel, le client VNC doit viser le port local du client, et non directement `192.168.11.128`. Or, sur la capture de RealVNC Viewer, l'adresse affichée est `192.168.11.128:2`. Nous pouvons donc confirmer la connexion VNC et la commande SSH, mais pas affirmer que la session graphique montrée est passée par ce tunnel. Une vérification indépendante du chiffrement, par exemple dans les journaux ou par analyse réseau, n'apparaît pas non plus dans les captures.

Le fichier de configuration affichait `localhost=yes`, alors que le test TCP direct vers l'adresse du serveur a réussi. Les captures ne permettent pas d'expliquer cette différence : elles peuvent correspondre à des moments ou à des configurations différents. Il faut vérifier la configuration effectivement appliquée avant de conclure que le port VNC est limité à la machine serveur.

## 4. Accès au bureau avec noVNC

### Préparation de noVNC et de Websockify

Dans `/opt`, nous avons cloné le dépôt noVNC :

```bash
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
```

La sortie indique que le clonage s'est terminé.

![Clonage du dépôt noVNC](captures/09-clonage-novnc.jpg)

La commande d'installation de Websockify apparaît sur la capture suivante :

```bash
sudo apt install websockify -y
```

La fin de l'installation n'est pas visible sur cette image. Lors du lancement de noVNC, la commande `which websockify` indique cependant que l'exécutable se trouve dans `/usr/bin/websockify`.

![Installation de Websockify](captures/10-installation-websockify.jpg)

### Lancement du proxy

Depuis `/opt/noVNC`, la liste des sessions montre l'affichage `:2` sur le port `5902`. Le proxy a ensuite été lancé avec :

```bash
./utils/novnc_proxy --vnc localhost:5902
```

La sortie indique une écoute sur le port `6080` et une redirection vers `localhost:5902`. Elle précise aussi qu'aucun certificat n'a été trouvé et que SSL/TLS n'est pas activé pour ce proxy.

![Lancement du proxy noVNC et session TigerVNC](captures/11-lancement-novnc.jpg)

### Test depuis Windows

Dans PowerShell, le port `6080` de l'adresse distante répond au test TCP. Un tunnel SSH est ensuite demandé :

```powershell
Test-NetConnection 192.168.11.128 -Port 6080
ssh -L 6080:localhost:6080 mahamat@192.168.11.128
```

![Test TCP du port 6080 et commande de tunnel SSH](captures/12-test-et-tunnel-novnc.jpg)

La page d'accueil noVNC s'affiche ensuite dans le navigateur à l'adresse `http://localhost:6080/vnc.html` :

![Page d'accueil noVNC ouverte dans le navigateur](captures/13-page-novnc.jpg)

Cette dernière capture montre que la page est chargée, mais elle affiche encore le bouton de connexion : elle ne montre pas de bureau distant ouvert dans noVNC ni d'interactions avec celui-ci. Le test sur l'adresse `192.168.11.128:6080`, effectué avant la commande SSH, démontre aussi un accès direct au port depuis le client à ce moment-là. La seule ouverture d'un tunnel ne supprime pas cette possibilité d'accès direct. Il reste donc à vérifier la connexion complète dans le navigateur, à contrôler le chemin réellement emprunté et à limiter l'exposition du proxy si l'accès doit se faire uniquement par SSH.

## 5. Observation complémentaire : XRDP

Une capture montre le redémarrage et l'état du service XRDP :

```bash
sudo systemctl restart xrdp
sudo systemctl status xrdp
```

Le service apparaît actif et écoute sur le port `3389`. XRDP concerne l'accès par RDP ; cette capture est une observation complémentaire et ne prouve pas une connexion VNC ou noVNC. Aucune session RDP ouverte n'est visible parmi les images reçues.

![État du service XRDP](captures/01-xrdp.jpg)

## 6. Questions de réflexion

### À quoi sert Websockify avec noVNC ?

noVNC s'exécute dans le navigateur et utilise une connexion WebSocket. Le serveur VNC, lui, attend une connexion utilisant le protocole VNC/RFB. Websockify sert d'intermédiaire entre les deux : il reçoit les échanges WebSocket du navigateur et les transmet au serveur VNC. Dans notre essai, le proxy écoute sur le port `6080` et vise le serveur VNC sur `localhost:5902`.

### Quelle différence entre noVNC et un client VNC classique ?

noVNC est un client web : son interface est ouverte dans un navigateur et utilise Websockify pour joindre le serveur VNC. Un client classique, comme RealVNC Viewer utilisé ici, est une application installée sur la machine cliente qui établit sa connexion VNC sans passer par l'interface web noVNC.

### Quels sont les avantages et les limites de noVNC ?

L'avantage principal est de pouvoir accéder à l'interface depuis un navigateur compatible, sans installer d'application VNC dédiée sur chaque poste. Cela facilite aussi l'accès depuis différents systèmes.

En contrepartie, il faut mettre en place et maintenir le serveur web/proxy et vérifier leur configuration de sécurité. Les fonctions disponibles et les performances peuvent aussi varier selon le navigateur, le réseau et le client natif choisi. Un accès web sans TLS, comme dans la sortie affichée lors de notre essai, ne chiffre pas lui-même les échanges ; il faut utiliser un moyen adapté tel qu'un tunnel SSH pour le trafic qui l'emprunte, ou configurer TLS, puis vérifier le résultat.

## 7. Bilan des vérifications

- **VNC :** session graphique XFCE ouverte dans RealVNC Viewer ; commande de tunnel SSH lancée, mais utilisation de ce tunnel par la session affichée non démontrée.
- **noVNC :** proxy lancé et page d'accueil ouverte dans le navigateur ; connexion au bureau et interactions dans noVNC non montrées.
- **Chiffrement :** aucune analyse indépendante du trafic ni consultation des journaux SSH n'apparaît sur les captures ; le proxy noVNC signale l'absence de TLS.
- **Redémarrage :** aucun test après redémarrage de la machine ne figure dans les captures. Le démarrage automatique de VNC et de noVNC reste donc à vérifier.

## Conclusion

Nous avons observé une session VNC fonctionnelle entre Windows et Ubuntu et préparé l'accès à cette session avec noVNC. Les manipulations montrent le rôle du serveur VNC, du client graphique et du proxy Websockify. Pour terminer les vérifications demandées, il reste à ouvrir réellement le bureau dans noVNC, à vérifier que les connexions empruntent le tunnel SSH prévu et à contrôler le comportement après redémarrage.
