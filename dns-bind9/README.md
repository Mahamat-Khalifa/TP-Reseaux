# Compte rendu de travaux pratiques : service DNS

![Logo de l'UCAD](ressources/logo-ucad.png)

**Université Cheikh Anta Diop de Dakar — École supérieure polytechnique**  
**Département Génie informatique — Licence 3 GLSI A**  
**Enseignement :** Services réseaux avancés  
**Enseignant :** Dr Keba GUEYE  
**Binôme :** Ali Bechir Mahamat Khalifa et Aboubacar Ousman Ali Haggar  
**Année universitaire :** 2026-2027

[Télécharger le rapport PDF](rapport-dns-bind9.pdf) · [Ouvrir le dossier des captures](captures/)

## Introduction

Le système DNS associe les noms de domaine aux informations nécessaires pour joindre des machines et des services. Son organisation est hiérarchique : la racine, les domaines de premier niveau et les domaines délégués participent à la résolution. Un résolveur récursif recherche la réponse pour le client et peut la conserver pendant la durée indiquée par le TTL. Un serveur faisant autorité répond, quant à lui, pour les zones qu'il héberge.

Ce travail met en pratique le chapitre sur le service DNS. Une première manipulation présente l'installation de BIND9, la création d'une zone simple et les tests de résolution directe et inverse. La seconde applique ces notions à un réseau de groupe avec un serveur primaire, un secondaire, des services accessibles par nom et des contrôles de sécurité.

Les enregistrements utilisés sont notamment **SOA** pour les paramètres de la zone, **NS** pour ses serveurs, **A** pour les adresses IPv4, **CNAME** pour les alias, **MX** pour la messagerie, **TXT** pour une information textuelle et **PTR** pour la résolution inverse. Le numéro de série du SOA doit être augmenté lors d'une modification afin que le secondaire puisse détecter la nouvelle version.

## Première partie — Mise en œuvre de BIND9

### 1. Installation et état du service

Sur la machine Ubuntu, l'installation de BIND9 et de ses utilitaires est lancée avec `apt`. Le service `named` est ensuite examiné avec `systemctl status` : il apparaît actif. Certains messages du journal indiquent que des destinations IPv6 ne sont pas joignables ; ils ne signifient pas à eux seuls que le service est arrêté.

![Installation de BIND9](captures/01.png)
*Figure 1 — Installation de BIND9 et de ses utilitaires.*

![État du service named](captures/02.png)
*Figure 2 — Vérification de l'état du service named.*

La commande `ss` permet de repérer les interfaces sur lesquelles `named` écoute sur le port DNS 53. Dans `named.conf.options`, les requêtes et la récursion sont limitées à l'hôte local et au réseau indiqué ; les redirecteurs configurés sont `8.8.8.8` et `1.1.1.1`.

![Écoute du port DNS](captures/03.png)
*Figure 3 — Écoute du service sur le port 53.*

![Options de BIND9](captures/04.png)
*Figure 4 — Configuration de l'écoute, de la récursion et des redirecteurs.*

### 2. Zone directe et premiers tests

La zone directe `glsi.local` et la zone inverse `11.168.192.in-addr.arpa` sont déclarées dans `named.conf.local`. Le fichier de zone directe contient un SOA, un NS, plusieurs enregistrements A, l'alias `web` et un MX. Les noms de domaine pleinement qualifiés se terminent par un point dans les fichiers de zone.

![Déclaration des zones](captures/05.png)
*Figure 5 — Déclaration des zones directe et inverse.*

![Fichier de zone directe](captures/06.png)
*Figure 6 — Contenu de la zone directe glsi.local.*

La validation avec `named-checkzone` renvoie `OK`. Après redémarrage du service, les requêtes `dig` vérifient successivement l'adresse associée à `www`, l'alias `web` et le serveur de messagerie. Le drapeau `aa` visible dans les réponses indique que le serveur interrogé fait autorité pour ces données.

![Validation et redémarrage](captures/07.png)
*Figure 7 — Validation de la zone et état du service après redémarrage.*

![Résolution du nom www](captures/08.png)
*Figure 8 — Réponse A pour www.glsi.local.*

![Résolution de l'alias web](captures/09.png)
*Figure 9 — Résolution du CNAME web vers www.glsi.local.*

![Résolution de l'enregistrement MX](captures/10.png)
*Figure 10 — Interrogation de l'enregistrement MX de glsi.local.*

### 3. Zone inverse et vérification depuis Windows

La zone inverse contient des PTR qui associent des adresses du réseau à des noms. Le fichier est validé avec `named-checkzone`. Le premier essai de résolution inverse affiche `SERVFAIL` ; après redémarrage de `named`, une nouvelle interrogation renvoie le PTR attendu pour `192.168.11.128`.

![Fichier de zone inverse](captures/11.png)
*Figure 11 — Création de la zone inverse et de ses enregistrements PTR.*

![Premier essai inverse](captures/12.png)
*Figure 12 — Validation du fichier et premier essai retournant SERVFAIL.*

![Redémarrage du serveur DNS](captures/13.png)
*Figure 13 — Redémarrage et contrôle de l'état de named.*

![Résolution inverse réussie](captures/14.png)
*Figure 14 — Résolution inverse de 192.168.11.128 vers ns1.glsi.local.*

Depuis Windows, `nslookup` interroge explicitement le serveur DNS : la capture montre une réponse pour `www.glsi.local` et une résolution inverse pour le client.

![Tests nslookup depuis Windows](captures/15.png)
*Figure 15 — Tests de résolution directe et inverse depuis Windows.*

## Deuxième partie — Serveur DNS du groupe 11

### 4. Environnement et cache récursif

Le domaine utilisé est `groupe11.lab`. Les serveurs DNS primaire et secondaire sont respectivement `192.168.11.10` et `192.168.11.11` ; les enregistrements de la zone prévoient également `dhcp` en `.5` et `srv-web` en `.20`. Le client Windows visible plus loin dispose d'une interface sur `192.168.10.0/24` ; il convient donc de tenir compte de sa configuration effective et du chemin réseau vers les serveurs DNS.

Sur le primaire, la commande `ss` montre une écoute sur `192.168.11.10:53`. Deux demandes successives pour `www.wikipedia.org` donnent 384 ms puis 0 ms. La diminution du TTL entre les réponses est cohérente avec l'utilisation du cache ; les mesures peuvent aussi varier selon l'état du réseau et du cache.

![Écoute DNS sur le primaire](captures/16.png)
*Figure 16 — Vérification de l'écoute du primaire sur le port 53.*

![Première requête récursive](captures/17.png)
*Figure 17 — Première interrogation : temps de réponse de 384 ms.*

![Deuxième requête récursive](captures/18.png)
*Figure 18 — Deuxième interrogation : temps de réponse de 0 ms.*

Une tentative de commande de purge du cache comporte une erreur de saisie ; les requêtes suivantes montrent encore des temps courts. Sur `www.debian.org`, les deux mesures affichées passent de 327 ms à 0 ms.

![Essais supplémentaires sur le cache](captures/19.png)
*Figure 19 — Requêtes supplémentaires et message lié à la commande de purge.*

![Comparaison des temps pour Debian](captures/20.png)
*Figure 20 — Comparaison de deux requêtes pour www.debian.org.*

### 5. Zones directe et inverse du groupe

La zone inverse est créée après un premier message indiquant que son fichier est absent. Une fois le fichier écrit, `named-checkzone` renvoie `OK`. Les deux zones sont ensuite validées et le service est redémarré.

![Création de la zone inverse](captures/21.png)
*Figure 21 — Création et validation du fichier de zone inverse.*

![Validation des deux zones](captures/22.png)
*Figure 22 — Validation de la zone directe et de la zone inverse.*

La requête inverse sur `192.168.11.20` renvoie `srv-web.groupe11.lab`. Les requêtes suivantes montrent le TXT, les alias `ssh` et `novnc` vers `srv-web`, l'adresse IPv4 du serveur web et le MX du domaine.

![Requête PTR](captures/23.png)
*Figure 23 — Résolution inverse de l'adresse du serveur web.*

![Enregistrements du domaine](captures/24.png)
*Figure 24 — Vérification des enregistrements TXT, CNAME, A et MX.*

### 6. Pare-feu et vérifications du client

Des règles UFW sont ajoutées pour autoriser les requêtes DNS UDP et TCP provenant du réseau `192.168.11.0/24`. La liste affiche aussi une autorisation générale sur le port 53, en IPv4 et en IPv6 : il faut donc revoir ces règles pour que le filtrage corresponde effectivement à une limitation au LAN.

![Règles UFW](captures/25.png)
*Figure 25 — Règles du pare-feu et état du filtrage du port 53.*

Depuis Windows, `nslookup` vérifie l'alias SSH. Une première tentative inverse comporte une adresse de serveur mal saisie ; les essais suivants interrogent les alias, le TXT, les serveurs NS, les PTR et un nom extérieur.

![Premier test nslookup](captures/26.png)
*Figure 26 — Résolution de l'alias SSH et première tentative inverse.*

![Tests de plusieurs enregistrements](captures/27.png)
*Figure 27 — Interrogation des alias, du TXT et des serveurs NS.*

![Tests directs et inverses](captures/28.png)
*Figure 28 — Tests des PTR et d'un nom externe depuis Windows.*

### 7. Serveur secondaire et transferts

Le serveur secondaire reçoit l'adresse `192.168.11.11/24`. Une requête adressée à ce serveur renvoie `192.168.11.20` pour `srv-web.groupe11.lab`. Son journal montre le transfert initial des zones directe et inverse avec le numéro de série 1.

![Configuration de ns2](captures/29.png)
*Figure 29 — Configuration de l'adresse du serveur secondaire.*

![Requête au secondaire](captures/30.png)
*Figure 30 — Réponse du secondaire pour srv-web.groupe11.lab.*

![Journal des transferts initiaux](captures/31.png)
*Figure 31 — Journal des premiers transferts des zones.*

Un essai AXFR montre le contenu de la zone et le numéro de série 2. Dans cet essai, aucune clé n'est indiquée dans la commande. La tentative suivante avec un fichier de clé affiche une erreur de permission ; elle ne permet donc pas d'établir à elle seule que la requête a été signée. Le journal ultérieur montre en revanche une notification et un transfert de la zone avec la clé TSIG `transfer-key`, puis le numéro de série 3.

![Transfert AXFR](captures/32.png)
*Figure 32 — Essai de transfert AXFR et lecture des enregistrements de la zone.*

![Essai de transfert avec fichier de clé](captures/33.png)
*Figure 33 — Tentative avec une clé et message de permission.*

![Notification et transfert TSIG](captures/34.png)
*Figure 34 — Journal de notification et transfert TSIG du serial 3.*

La même capture interroge `version.bind` : `ns2` répond `inconnue`, tandis que la version de `ns1` reste visible. Un contrôle complémentaire est nécessaire après masquage sur le primaire. Il reste également à tester le refus d'un AXFR depuis un client non autorisé et la résolution par `ns2` après arrêt effectif de `ns1`.

![Contrôle complémentaire du pare-feu](captures/35.png)
*Figure 35 — Nouvelle consultation des règles UFW du primaire.*

### 8. Résolution et accès aux services

Une règle NRPT Windows dirige les requêtes du domaine `groupe11.lab` vers les serveurs `.10` et `.11`. La résolution de l'alias SSH aboutit à `srv-web.groupe11.lab`, puis à `192.168.11.20`. La connexion SSH par nom ouvre une session sur le serveur et noVNC est accessible par son alias dans le navigateur.

![Règle DNS côté Windows](captures/36.png)
*Figure 36 — Configuration NRPT et résolution de l'alias SSH.*

![Connexion SSH par nom](captures/37.png)
*Figure 37 — Connexion SSH à ssh.groupe11.lab.*

![Accès noVNC par nom](captures/38.png)
*Figure 38 — Accès à noVNC par novnc.groupe11.lab.*

![Résolution de l'alias depuis Windows](captures/39.png)
*Figure 39 — Vérification des réponses CNAME et A sur le client Windows.*

Le suffixe `groupe11.lab` apparaît sur l'interface du client. La commande `ping srv-web` résout le nom court et obtient des réponses de `192.168.11.20`. La capture établit la résolution et la connectivité, mais la présence de la règle NRPT ne permet pas de conclure que les adresses DNS proviennent de Kea : les options du bail DHCP et les DNS reçus restent à contrôler.

![Résolution et ping du nom court](captures/40.png)
*Figure 40 — Résolution du nom court srv-web et test de connectivité.*

## Conclusion

Les manipulations ont permis d'installer BIND9, de construire et valider des zones directe et inverse, d'observer le cache récursif et d'interroger les principaux types d'enregistrements. Le serveur secondaire répond pour la zone, et son journal montre la propagation d'une nouvelle version par transfert TSIG. Les alias DNS ont aussi été utilisés pour accéder aux services SSH et noVNC.

Les derniers contrôles concernent les options DNS réellement distribuées par Kea, le refus d'un transfert depuis un client non autorisé, la continuité après arrêt du primaire et la correction des autorisations DNS trop larges dans UFW. Ces points permettront de compléter la vérification de l'ensemble de la configuration.

## Annexe — Énoncé du travail de groupe

![Énoncé du TP DNS](captures/enonce.jpg)
*Figure 41 — Énoncé du travail pratique sur le domaine du groupe.*
