# TP : accès à distance avec RDP et XRDP

**Université Cheikh Anta Diop — École supérieure polytechnique**  
**Département Génie informatique — Services réseaux avancés**  
**Classe :** L3 GLSI A  
**Membres du groupe :** Ali Bechir Mahamat Khalifa et Aboubacar Ousman Ali Haggar

## Objectif

Étudier l'accès à un bureau Linux à distance avec RDP et le service XRDP.

## Environnement observé

La capture disponible provient de la machine Ubuntu utilisée pour les autres TP. Elle montre l'état du service XRDP. Le poste client utilisé pour une éventuelle connexion RDP n'est pas montré dans cette capture.

## Vérification du service

Les commandes suivantes apparaissent sur la capture :

```bash
sudo systemctl restart xrdp
sudo systemctl status xrdp
```

Le service apparaît actif et la sortie indique une écoute sur le port TCP 3389.

![État du service XRDP](captures/01-xrdp.jpg)

## Résultat et suite du TP

Cette capture montre l'état du service après son redémarrage. Elle ne montre pas de session graphique ouverte avec un client RDP. Le rapport pourra être complété avec la configuration utilisée, les étapes de connexion, les captures du bureau distant et les éventuelles difficultés rencontrées.
