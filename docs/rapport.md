# Mini rapport - Simulation reseau VLAN, DHCP et DNS

## 1. Introduction

Ce projet presente la conception et la simulation d'un reseau local segmente en VLAN. L'objectif est de separer les services d'une petite organisation tout en gardant une communication possible entre les VLAN grace au routage inter-VLAN.

## 2. Objectifs

Les objectifs techniques sont :

- creer trois VLAN distincts ;
- definir un plan d'adressage IPv4 clair ;
- configurer un lien trunk entre le switch et le routeur ;
- mettre en place le routage inter-VLAN ;
- distribuer automatiquement les adresses IP avec DHCP ;
- configurer un DNS interne ;
- valider le fonctionnement par des tests.

## 3. Topologie

La topologie utilise un routeur R1, un switch S1, quatre postes clients et un serveur DNS. Le lien entre R1 et S1 transporte les VLAN 10, 20 et 30 en mode trunk.

Capture a ajouter :

```text
captures/01-topologie.png
```

## 4. Plan d'adressage

| VLAN | Service | Reseau | Passerelle |
| --- | --- | --- | --- |
| 10 | Administration | `192.168.10.0/24` | `192.168.10.1` |
| 20 | Etudiants | `192.168.20.0/24` | `192.168.20.1` |
| 30 | Serveurs | `192.168.30.0/24` | `192.168.30.1` |

Le serveur DNS utilise l'adresse fixe `192.168.30.10`.

## 5. Configuration VLAN

Le switch S1 contient trois VLAN. Les ports d'acces sont affectes selon le service, puis le port G0/1 est configure en trunk vers le routeur R1.

Capture a ajouter :

```text
captures/02-show-vlan-brief.png
```

## 6. Configuration DHCP

Le routeur R1 fournit un pool DHCP par VLAN. Les adresses de `x.x.x.1` a `x.x.x.20` sont reservees afin de garder de la place pour les passerelles et les equipements fixes.

Capture a ajouter :

```text
captures/03-dhcp-client.png
```

## 7. Configuration DNS

Le serveur du VLAN 30 heberge le service DNS interne. Le nom `intranet.local` pointe vers `192.168.30.10`.

Capture a ajouter :

```text
captures/04-dns-service.png
```

## 8. Tests realises

| Test | Resultat attendu |
| --- | --- |
| DHCP sur PC client | Le PC recoit une adresse du bon VLAN |
| Ping passerelle | Reponse de la passerelle du VLAN |
| Ping serveur DNS | Reponse de `192.168.30.10` |
| Ping `intranet.local` | Resolution DNS puis reponse |
| `show vlan brief` | Ports associes aux bons VLAN |

## 9. Probleme rencontre et correction

Lors de la verification, certains postes clients affichaient `0.0.0.0` comme adresse IPv4. Cela indiquait que le DHCP n'etait pas recu par les PC. La correction a consiste a verifier le cablage, les ports d'acces du switch et le lien trunk entre le switch et le routeur. Apres correction, les clients ont recu une adresse du bon VLAN et les tests de ping vers la passerelle et vers le serveur DNS ont fonctionne.

## 10. Conclusion

La simulation montre une architecture reseau simple, lisible et evolutive. Les VLAN permettent d'organiser les postes par service, le DHCP simplifie l'administration des adresses IP, et le DNS interne facilite l'acces aux ressources de l'entreprise.
