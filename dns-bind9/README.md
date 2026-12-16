# TP DNS avec BIND9 et Kea

> Les captures de votre TP utilisent **groupe11.lab** et **192.168.11.0/24**. Le laboratoire `groupe42.lab` documenté plus bas est une reproduction distincte, réalisée avant la réception de vos captures.

**Binôme :** Ali Bechir Mahamat Khalifa et Aboubacar Ousman Ali Haggar  
**Formation :** L3 GLSI A — ESP / UCAD

## Résultats de votre environnement groupe11

Les captures transmises montrent des manipulations effectuées dans votre environnement VMware. Les résultats ci-dessous sont issus de vos images ; ils sont distincts du laboratoire `groupe42.lab` décrit ensuite.

### Cache récursif

Deux requêtes `dig @192.168.11.10 www.wikipedia.org` donnent respectivement **384 ms** puis **0 ms**. Les TTL des réponses baissent entre les deux captures : le résultat est cohérent avec l'utilisation du cache.

![Première requête DNS](captures-reelles/17.png)
*Première requête : 384 ms.*

![Seconde requête DNS](captures-reelles/18.png)
*Seconde requête : 0 ms.*

### Zones et enregistrements

La zone directe `groupe11.lab` et la zone inverse `11.168.192.in-addr.arpa` sont validées par `named-checkzone`. Un `dig -x` sur `192.168.11.20` renvoie `srv-web.groupe11.lab`. Les captures montrent aussi le TXT, le MX et les deux CNAME `ssh` et `novnc` vers `srv-web`, dont l'adresse est `192.168.11.20`.

![Validation des deux zones](captures-reelles/22.png)
*Les deux commandes `named-checkzone` renvoient `OK`.*

![Réponse PTR du serveur web](captures-reelles/23.png)
*Résolution inverse de 192.168.11.20.*

![TXT, CNAME et MX](captures-reelles/24.png)
*Interrogation des alias, de l'enregistrement TXT et du MX.*

### Secondaire, propagation et transfert

Le secondaire `192.168.11.11` répond aux requêtes. Son journal montre un premier transfert puis, plus tard, une notification et un transfert signé TSIG portant le serial à **3**.

![Secondaire DNS](captures-reelles/30.png)
*Réponse du secondaire pour `srv-web.groupe11.lab`.*

![Journal du premier transfert](captures-reelles/31.png)
*Le journal présente les transferts des zones directe et inverse avec le serial 1.*

![Notification et transfert signés TSIG](captures-reelles/34.png)
*Le journal du secondaire montre la réception de NOTIFY et le transfert du serial 3 avec `transfer-key`.*

Une capture plus ancienne montre aussi un AXFR réussi depuis `ns2` **sans clé fournie à `dig`** : elle ne démontre donc pas qu'un transfert non signé était bloqué à ce moment-là. Une autre capture affiche `Couldn't read key ... permission denied` pour une commande avec `-k` ; les lignes suivantes ne permettent pas de conclure que cet appel précis était signé. Il faut réaliser un test négatif depuis un client non autorisé et un test signé explicite après la configuration finale.

![AXFR non signé depuis ns2](captures-reelles/32.png)
*AXFR réussi sans option TSIG visible, à interpréter selon la configuration en vigueur à cet instant.*

![Erreur de lecture de clé](captures-reelles/33.png)
*La commande avec `-k` affiche une erreur de permission sur le fichier de clé.*

L'arrêt effectif de `ns1` suivi d'une résolution par `ns2` n'est pas montré dans les images reçues. Cette bascule est testée séparément dans le laboratoire de reproduction ci-dessous.

### SSH, noVNC et client

![Connexion SSH par nom](captures-reelles/37.png)
*La connexion `ssh mahamat@ssh.groupe11.lab` aboutit à une session sur `srv-web`.*

![Connexion noVNC par nom](captures-reelles/38.png)
*Le navigateur affiche une session graphique à l'adresse `novnc.groupe11.lab:6080/vnc.html`.*

![Résolution et ping par nom court](captures-reelles/40.png)
*Le nom court `srv-web` est résolu en `192.168.11.20` et répond au ping.*

La capture client montre l'adresse `192.168.10.50` et le suffixe `groupe11.lab`, alors que les serveurs DNS et web présentés sont en `192.168.11.0/24`. Une autre capture montre une règle Windows NRPT qui dirige `groupe11.lab` vers `192.168.11.10` et `.11` : le ping prouve la résolution du nom court, mais ne suffit pas à prouver que Kea a distribué ces DNS. Pour le démontrer, il faut afficher les options DHCP et les serveurs DNS réellement reçus par l'interface client, en tenant compte de la règle NRPT.

![Règle DNS Windows](captures-reelles/36.png)
*La résolution du domaine est également orientée par une règle NRPT sur le client Windows.*

### Points de sécurité à vérifier

![Règles UFW observées](captures-reelles/25.png)
*UFW contient des règles limitées au LAN mais aussi une règle `53 ALLOW IN Anywhere`, ainsi qu'une règle IPv6 large pour le port 53.*

La règle générale d'autorisation du port 53 peut permettre des requêtes extérieures malgré les règles limitées au LAN : la configuration finale et l'ordre des règles doivent être revérifiés. Dans le journal du secondaire, le test de version retourne `inconnue` pour ns2 mais affiche encore la version BIND de ns1 ; le masquage sur ns1 reste donc à confirmer. Les captures suffisent pour illustrer une grande partie du TP, mais les essais négatifs AXFR, la bascule après arrêt de ns1, la distribution DNS par Kea et ces points de sécurité nécessitent les vérifications complémentaires indiquées ci-dessus.

---

# Reproduction complémentaire en laboratoire isolé

## Objectif et environnement

Mettre en place un DNS primaire avec cache, des zones directe et inverse, un secondaire et une distribution des paramètres DNS par Kea. Avant réception des captures du groupe 11, le laboratoire de reproduction a utilisé **X = 42**, le domaine `groupe42.lab` et le réseau `192.168.42.0/24`. Remplacer `42` par votre numéro de groupe pour le déploiement demandé.

| Machine | Adresse du laboratoire | Rôle |
| --- | --- | --- |
| ns1 | 192.168.42.10 | DNS primaire et cache récursif |
| ns2 | 192.168.42.11 | DNS secondaire faisant autorité pour les zones du TP |
| dhcp | 192.168.42.5 | Kea DHCPv4 |
| srv-web | 192.168.42.20 | Adresse cible de `ssh` et `novnc` |
| client1 | 192.168.42.100 | Client DHCP |

**Périmètre de la preuve :** l'essai a été réalisé le 16 décembre 2026 dans un laboratoire Ubuntu WSL isolé avec des espaces réseau, deux processus BIND, un serveur Kea et un client DHCP. Il ne s'agit pas de cinq machines VMware distinctes. Les adresses des serveurs sont portées par le même espace réseau de laboratoire ; le client est dans un espace distinct. Les sorties ci-dessous sont issues des commandes réellement exécutées. Les connexions applicatives SSH et noVNC ne sont pas attestées par ces essais ; voir la section 4. Aucune capture d'écran n'a pu être prise pour cette reproduction : ses journaux textuels sont fournis comme preuves. Les captures de votre environnement figurent dans la première partie.

## 1. Cache récursif et redirecteur

Sur ns1, BIND écoute sur `192.168.42.10`, limite les requêtes et la récursion au LAN et utilise un redirecteur. Dans le laboratoire, celui-ci est un serveur DNS faisant autorité pour `example.test` à `192.168.42.53`, séparé des deux serveurs du TP. Il permet de mesurer le cache sans dépendre d'Internet. Dans un déploiement réel, le remplacer par un résolveur accessible et autorisé.

Extrait de [named-primary.conf.exemple](configuration/named-primary.conf.exemple) :

```conf
acl lan { 192.168.42.0/24; localhost; };
options {
    listen-on port 53 { 192.168.42.10; };
    recursion yes;
    allow-query { lan; };
    allow-recursion { lan; };
    allow-query-cache { lan; };
    forward only;
    forwarders { 192.168.42.53; };
    version "not disclosed";
};
```

Lancer deux fois la même requête :

```bash
dig @192.168.42.10 www.example.test A +noall +answer +stats
sleep 2
dig @192.168.42.10 www.example.test A +noall +answer +stats
```

Dans [le relevé des résolutions](preuves/02-resolutions.txt), les deux temps indiqués sont **0 ms** ; ils sont arrondis à la milliseconde et ne suffisent pas à établir un gain de temps. Le TTL diminue de **300 à 298 secondes**, ce qui est cohérent avec une réponse en cache. Le [journal du redirecteur](preuves/08-journal-redirecteur.txt) montre une seule requête pour ce nom pendant l'essai.

## 2. Zone directe

La [zone directe testée](configuration/groupe42.zone) contient un SOA, deux NS, les A des cinq machines, `ssh` et `novnc` comme CNAME de `srv-web`, ainsi qu'un MX et un TXT. Le MX est un enregistrement d'exemple ; il ne prouve pas qu'un service de messagerie est installé.

```dns
$TTL 300
@ IN SOA ns1.groupe42.lab. admin.groupe42.lab. ( 2026121602 30 15 3600 60 )
  IN NS ns1.groupe42.lab.
  IN NS ns2.groupe42.lab.
  IN MX 10 srv-web.groupe42.lab.
  IN TXT "TP DNS groupe42"
ns1     IN A 192.168.42.10
ns2     IN A 192.168.42.11
dhcp    IN A 192.168.42.5
srv-web IN A 192.168.42.20
client1 IN A 192.168.42.100
ssh     IN CNAME srv-web.groupe42.lab.
novnc   IN CNAME srv-web.groupe42.lab.
```

`client1` est ici associé à `.100` pour l'essai avec une plage DHCP réduite à cette seule adresse ; ce n'est pas une mise à jour DNS dynamique.

```bash
named-checkzone groupe42.lab /etc/bind/primary/groupe42.zone
dig @192.168.42.10 groupe42.lab SOA
dig @192.168.42.10 groupe42.lab NS
dig @192.168.42.10 groupe42.lab MX
dig @192.168.42.10 groupe42.lab TXT
dig @192.168.42.10 ssh.groupe42.lab A
dig @192.168.42.10 novnc.groupe42.lab A
```

La vérification de la zone et de la configuration passe dans [01-validation.txt](preuves/01-validation.txt). Les réponses SOA, NS, A, CNAME, MX et TXT figurent dans [02-resolutions.txt](preuves/02-resolutions.txt). Le fichier soumis à `named-checkzone` portait le serial initial `2026121601` ; le fichier fourni a ensuite été modifié pour l'essai de propagation et porte le serial `2026121602`.

## 3. Zone inverse

La [zone inverse](configuration/reverse.zone) est `42.168.192.in-addr.arpa` pour le sous-réseau `192.168.42.0/24`. Les quatre machines à adresse fixe ont leurs enregistrements PTR :

```dns
5  IN PTR dhcp.groupe42.lab.
10 IN PTR ns1.groupe42.lab.
11 IN PTR ns2.groupe42.lab.
20 IN PTR srv-web.groupe42.lab.
```

```bash
named-checkzone 42.168.192.in-addr.arpa /etc/bind/primary/reverse.zone
dig @192.168.42.10 -x 192.168.42.20 +short
```

Résultat vérifié : `srv-web.groupe42.lab.`. Les quatre réponses sont dans [02-resolutions.txt](preuves/02-resolutions.txt).

## 4. Accès SSH et noVNC par nom

Les requêtes DNS confirment que les deux alias pointent vers `srv-web.groupe42.lab`, lui-même associé à `192.168.42.20`. Pour terminer l'essai sur un véritable `srv-web` disposant des services et des identifiants adéquats :

```bash
ssh utilisateur@ssh.groupe42.lab
curl -I http://novnc.groupe42.lab:6080/vnc.html
```

Puis ouvrir `http://novnc.groupe42.lab:6080/vnc.html` dans le navigateur et réaliser la connexion noVNC. Le port et le chemin dépendent de votre installation. **Les connexions SSH et noVNC n'ont pas été exécutées dans ce laboratoire** : la résolution d'un nom ne prouve pas qu'un service applicatif est disponible.

## 5. Distribution DNS par Kea

L'exemple de [configuration Kea](configuration/kea.json) distribue les DNS primaire et secondaire ainsi que le domaine :

```json
"option-data": [
  {"name": "domain-name-servers", "data": "192.168.42.10, 192.168.42.11"},
  {"name": "domain-name", "data": "groupe42.lab"}
]
```

Kea 2.4.1 attribue `192.168.42.100/24` au client. Le client configure les deux DNS et le domaine de recherche à partir du bail ; `ping -c 1 srv-web` résout `srv-web.groupe42.lab` en `192.168.42.20` et reçoit une réponse. Les détails figurent dans [05-dhcp-dns.txt](preuves/05-dhcp-dns.txt), [client-dhcp.txt](preuves/client-dhcp.txt) et [05-kea-validation.txt](preuves/05-kea-validation.txt). L'adresse `.20` est présente dans le même espace réseau que les serveurs DNS du laboratoire ; la réponse ICMP ne prouve donc pas l'existence d'une VM web distincte.

## 6. Secondaire, NOTIFY et transfert AXFR

Le secondaire est configuré en `type secondary` pour les deux zones. Sur le primaire, `notify yes` et `also-notify` signalent les modifications ; `allow-transfer` impose la clé TSIG et l'adresse de ns2. Le fichier [named-secondary.conf.exemple](configuration/named-secondary.conf.exemple) configure `primaries` avec la clé et fixe l'adresse source de transfert à `.11`.

Résultats :

1. Le secondaire reçoit la zone initiale avec le serial `2026121601`.
2. Le serial de la zone directe est incrémenté à `2026121602`, et `test-propagation.groupe42.lab` est ajouté avec l'adresse `192.168.42.21`.
3. Le journal de ns2 montre un `NOTIFY` signé puis le transfert du serial `2026121602`. Une requête sur ns2 renvoie le nouvel enregistrement.
4. Un AXFR depuis l'adresse client `.100`, sans clé, échoue. Un AXFR signé provenant de `.11` réussit.
5. Après arrêt du processus primaire, ns2 répond `NOERROR` et fournit encore `srv-web.groupe42.lab A 192.168.42.20`.

Consulter [03-transfert.txt](preuves/03-transfert.txt), [07-journal-secondaire.txt](preuves/07-journal-secondaire.txt) et [04-bascule.txt](preuves/04-bascule.txt). **Ns2 est ici uniquement autoritatif :** la continuité de résolution externe récursive après l'arrêt de ns1 n'a pas été configurée ni testée.

## 7. Sécurisation

Une clé TSIG de **test uniquement** a servi à signer le transfert et les notifications. Pour un véritable déploiement, générer une nouvelle clé HMAC-SHA256, la transmettre par un canal sûr à ns2, limiter sa lecture au service BIND et ne pas la placer dans Git :

```bash
sudo sh -c 'umask 027; tsig-keygen -a hmac-sha256 transfer-key > /etc/bind/transfer.key; chown root:bind /etc/bind/transfer.key'
```

Le laboratoire utilise un `allow-transfer` qui combine la restriction à `.11` et la clé. Les exemples de configuration emploient `${LAB_DNS}` comme **espace réservé textuel** : BIND ne le remplace pas automatiquement. Adapter les chemins et installer la clé sur les deux serveurs avant utilisation. La valeur du secret de test a été masquée dans les journaux publiés.

`version "not disclosed";` remplace la version renvoyée à une requête `version.bind` ; le résultat est visible dans [04-bascule.txt](preuves/04-bascule.txt).

Dans l'espace réseau isolé, quatre règles iptables ont autorisé le LAN vers le port DNS 53 UDP et TCP, puis rejeté les autres sources. Le client LAN a obtenu une réponse dans les deux protocoles. Les essais depuis `192.168.43.100` ont expiré et les compteurs des règles DROP ont augmenté pour UDP et TCP : voir [06-filtrage.txt](preuves/06-filtrage.txt). Ces règles n'ont pas été installées sur le pare-feu Windows ou sur une machine de production. Avant toute application réelle, vérifier l'ordre des règles existantes et conserver l'accès d'administration.

Les journaux du secondaire montrent les NOTIFY et transferts signés ; les requêtes `dig` indiquent les réponses et les refus. Sur les VM réelles, consulter en complément `journalctl -u bind9` ou le nom du service fourni par la distribution.

## 8. État des vérifications

| Exigence | Résultat |
| --- | --- |
| Cache et redirecteur | Vérifié dans le laboratoire ; temps identiques à 0 ms, TTL décroissant et une requête observée au redirecteur |
| Zones directe et inverse | Validées et interrogées avec BIND et `dig` |
| DHCP, options DNS et nom court | Bail, DNS, domaine de recherche et `ping srv-web` vérifiés dans le laboratoire |
| Secondaire, serial et panne du primaire | Transfert signé, propagation et réponse autoritative après arrêt vérifiés |
| TSIG, version et filtrage TCP/UDP | Testés dans l'espace réseau isolé |
| Connexion SSH et noVNC par nom | Non testées dans la reproduction ; attestées sur votre environnement groupe11 par les captures ci-dessus |
| Captures graphiques | Captures groupe11 fournies ; pas de capture pour la reproduction isolée |

## Références

- [Manuel administrateur BIND 9](https://bind9.readthedocs.io/en/v9.18.39/)
- [Documentation Kea DHCPv4 et options](https://kea.readthedocs.io/en/kea-2.6.4/arm/dhcp4-srv.html)
