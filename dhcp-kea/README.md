# TP DHCPv4 avec Kea, MariaDB et Wireshark

**Groupe :** Ali Bechir Mahamat Khalifa et Aboubacar Ousman Ali Haggar  
**Formation :** L3 GLSI A — ESP / UCAD

## Objectifs et périmètre

Configurer un serveur Kea DHCPv4 avec une plage d'adresses et une réservation MAC, observer un échange DHCP Discover / Offer / Request / ACK, puis consulter les baux dans MariaDB et via l'API Kea.

Ce compte rendu distingue deux environnements :

- **VM VMware d'origine** : les captures fournies montrent les étapes effectivement réalisées et leurs résultats ; elles ne montrent pas tous les fichiers de configuration ni toutes les commandes.
- **Laboratoire de reproduction isolé sous Ubuntu WSL** : Kea 2.4.1 et un client DHCP ont été lancés dans deux espaces réseau temporaires reliés par une paire veth. Les captures Wireshark et les fichiers `labo/` proviennent de cet essai complémentaire. Ce n'est pas une capture du réseau VMware d'origine. Le laboratoire utilise un stockage des baux en mémoire, pas MariaDB.

## 1. Préparation du réseau VMware et installation

La VM possède un adaptateur NAT pour l'accès extérieur et un second adaptateur relié au réseau privé VMnet2. Le réseau VMnet2 est configuré en mode *host-only* sur `192.168.10.0/24`, sans le service DHCP VMware. Ainsi Kea peut distribuer les adresses sur le réseau de TP.

![Réseaux VMware et VMnet2](captures/origine-07.jpg)
*Figure 1 — Configuration VMnet2 : réseau privé et serveur DHCP VMware désactivé.*

![Second adaptateur de la VM](captures/origine-08.jpg)
*Figure 2 — Second adaptateur de la VM raccordé à VMnet2 ; le premier reste en NAT.*

![Adresse NAT et accès réseau](captures/origine-01.jpg)
*Figure 3 — L'interface `ens33` a l'adresse `192.168.11.128/24` ; le ping vers 8.8.8.8 reçoit 11 réponses. Cela valide la connectivité IP à ce moment, pas la résolution DNS.*

![Installation Kea](captures/origine-02.jpg)
*Figure 4 — Installation demandée de `kea-dhcp4-server` et de ses dépendances ; l'écran montre le téléchargement, pas sa fin.*

Sous Ubuntu, les commandes usuelles de préparation sont :

```bash
sudo apt update
sudo apt install kea-dhcp4-server kea-admin mariadb-server tcpdump
ip -br address
```

![Interfaces et écoute tcpdump](captures/origine-09.jpg)
*Figure 5 — `ens33` porte l'adresse NAT ; `ens37` porte `192.168.10.1/24` sur le réseau privé. `tcpdump` écoute les ports DHCP, sans paquet affiché à ce stade.*

## 2. Configuration DHCPv4 et état du service

Dans le laboratoire reproduit, le fichier [kea-labo.json](labo/kea-labo.json) associe l'interface `tpkea-s` au sous-réseau `192.168.10.0/24`. La plage dynamique est `192.168.10.100–192.168.10.150` ; la MAC `00:50:56:c0:00:02` est réservée à `192.168.10.50`, hors de cette plage. Ce fichier est un exemple vérifié dans le laboratoire ; la plage exacte configurée sur la VM d'origine n'est pas visible dans les captures.

Extrait de la réservation testée :

```json
{
  "subnet": "192.168.10.0/24",
  "id": 1,
  "pools": [{"pool": "192.168.10.100 - 192.168.10.150"}],
  "reservations": [{
    "hw-address": "00:50:56:c0:00:02",
    "ip-address": "192.168.10.50"
  }]
}
```

Sur la VM d'origine, adapter l'interface dans `/etc/kea/kea-dhcp4.conf` à `ens37`, puis valider et relancer :

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
```

Dans le laboratoire, la validation a été exécutée dans l'espace réseau où l'interface existe ; son résultat figure dans [config-validation.log](labo/config-validation.log). Le redémarrage systemd de la VM d'origine et le résultat de son `kea-dhcp4 -t` ne sont pas visibles dans les captures.

![Premier état Kea](captures/origine-03.jpg)
*Figure 6 — `isc-dhcp-server` est absent : les deux messages rouges ne sont donc pas une erreur d'arrêt de Kea. Kea est actif, mais le journal avertit qu'aucune interface n'est configurée pour l'écoute à cet instant.*

![État ultérieur de Kea](captures/origine-04.jpg)
*Figure 7 — Le service Kea est actif lors d'une vérification ultérieure. L'état « running » seul ne prouve pas l'attribution d'un bail ; celle-ci est vérifiée plus loin.*

## 3. Cycle DORA observé avec Wireshark

Une véritable capture réseau a été effectuée dans le laboratoire isolé : Kea et le client ont échangé sur une paire veth. Le fichier brut [dora-kea.pcap](labo/dora-kea.pcap) peut être ouvert dans Wireshark. L'image ci-dessous est une capture réelle de Wireshark, rognée pour garder le filtre et la liste des paquets sans la souris.

![Quatre paquets DORA affichés dans Wireshark](captures/wireshark-dora.png)
*Figure 8 — Échange de la transaction `0x9f269c2c` : Discover, Offer, Request et ACK.*

| Ordre | Message | Rôle observé |
| --- | --- | --- |
| 1 | DHCP Discover | Le client recherche un serveur DHCP. |
| 2 | DHCP Offer | Le serveur `192.168.10.1` propose `192.168.10.50`. |
| 3 | DHCP Request | Le client demande l'adresse proposée. |
| 4 | DHCP ACK | Le serveur confirme le bail. |

Le filtre de la capture sélectionne une seule transaction : `dhcp.id == 0x9f269c2c`. Pour afficher l'ensemble du trafic DHCP, utiliser `bootp` lorsque ce nom est accepté par la version de Wireshark, ou `dhcp` sur la version utilisée ici. La capture complète contient également une libération et une autre transaction.

## 4. Réservation par adresse MAC

Dans la VM d'origine, la carte VMware VMnet2 a d'abord une adresse automatique `169.254.112.47` et DHCP activé. Cette situation montre l'absence de bail utilisable à cet instant ; elle ne démontre pas à elle seule la cause de l'échec.

![Adresse automatique avant obtention du bail](captures/suite-04.jpg)
*Figure 9 — L'interface VMnet2 possède une adresse APIPA avant l'attribution du bail.*

![Configuration du client Windows](captures/origine-10.jpg)
*Figure 10 — Identification de la carte et activation de DHCP côté Windows ; la métrique de l'interface est fixée à 9999.*

![Adresse du client Windows](captures/suite-02.jpg)
*Figure 11 — La carte VMnet2 obtient `192.168.10.50/24`, avec `192.168.10.1` comme serveur DHCP et passerelle, et le suffixe `glsi.local`.*

La capture précédente démontre une attribution ; elle ne prouve pas à elle seule la présence d'une réservation ni des attributions répétées sur la VM d'origine. En revanche, dans le laboratoire séparé, la même MAC est configurée en réservation : deux demandes successives, séparées par une libération, ont reçu `192.168.10.50`. Voir [client.log](labo/client.log), [client-second.log](labo/client-second.log) et [kea.log](labo/kea.log). L'adresse finale est visible dans [client-seconde-adresse.log](labo/client-seconde-adresse.log).

## 5. Base MariaDB et API Kea

![Connexion MariaDB](captures/origine-05.jpg)
*Figure 12 — Le paquet MariaDB est installé et la connexion au client fonctionne. Une première commande mal saisie a échoué avant la connexion.*

![Base kea et paramètre de fonctions](captures/origine-06.jpg)
*Figure 13 — La base `kea` est sélectionnée et ne contient aucune table au moment de cette capture ; le paramètre `log_bin_trust_function_creators` est activé pour la session globale. Cette image ne montre pas l'initialisation du schéma.*

L'initialisation du schéma est réalisée une seule fois sur une base préparée et vide, avec la version de `kea-admin` correspondant au serveur. Par exemple, après création de la base et d'un compte disposant des droits nécessaires :

```bash
kea-admin db-init mysql -u kea_user -p 'MOT_DE_PASSE' -n kea
```

Cette commande expose potentiellement le mot de passe dans l'historique ou la liste des processus ; employer un compte de laboratoire et une méthode de gestion des secrets adaptée. Ne pas réinitialiser une base contenant déjà des tables ou des baux. Le fichier Kea doit ensuite utiliser un `lease-database` de type `mysql` et les identifiants appropriés ; la disponibilité du connecteur ou du hook MySQL dépend de la version installée. Les captures ne montrent ni la commande `db-init` ni la configuration complète du backend : ces étapes ne peuvent pas être attestées ici.

![Authentification de l'agent de contrôle](captures/suite-03.jpg)
*Figure 14 — L'installation de l'agent de contrôle demande une authentification ; les fichiers de mot de passe restent hors du dépôt.*

![Bail dans MariaDB et API Kea](captures/suite-01.jpg)
*Figure 15 — La requête SQL renvoie le bail `192.168.10.50`, associé à la MAC `005056C00002`. L'appel API authentifié `lease4-get-all` retourne un bail IPv4 pour la même adresse et la même MAC, avec `result: 0` et une durée de validité de 3 600 secondes.*

Cette dernière capture établit que le bail est présent dans la table MariaDB `lease4` et renvoyé par l'API au moment de l'essai. Elle ne montre pas à elle seule l'initialisation de la base, les paramètres exacts du backend, ni le détail de l'installation des hooks. Les sorties SQL et API proviennent de la VM d'origine, tandis que la trace DORA provient du laboratoire isolé.

## Bilan et éléments à compléter

Le serveur visible dans les captures a attribué `192.168.10.50` au client Windows ; le même bail apparaît dans MariaDB et dans l'API. L'essai complémentaire, réalisé dans un autre environnement, montre le cycle DORA et deux attributions de l'adresse réservée. Pour documenter complètement **la VM d'origine**, ajouter une capture de `kea-dhcp4 -t`, le fichier de configuration en masquant les secrets, la preuve de `kea-admin db-init` ou de la version du schéma, et un essai de renouvellement répété avec la réservation MAC. Ne pas réexécuter `db-init` sur la base existante.

La cinquième image de la seconde série est identique à la quatrième ; elle est représentée une seule fois en figure 9. Les quinze images reçues ont ainsi été examinées.

## Références

- [Administration des bases de données Kea](https://kea.readthedocs.io/en/kea-3.2.1/arm/admin.html)
- [Configuration du serveur DHCPv4 Kea](https://kea.readthedocs.io/en/kea-3.0.1/arm/dhcp4-srv.html)
- [Bibliothèques de hooks et commandes des baux](https://kea.readthedocs.io/en/stable/arm/hooks.html)
