# Plan d'adressage IP

## Choix d'adressage

Le reseau utilise une adresse privee de classe C par VLAN. Chaque VLAN dispose d'un sous-reseau `/24`, ce qui donne jusqu'a 254 adresses utilisables par service.

## Tableau des VLAN

| VLAN | Nom | Reseau | Masque | Passerelle | Plage DHCP |
| --- | --- | --- | --- | --- | --- |
| 10 | Administration | `192.168.10.0` | `255.255.255.0` | `192.168.10.1` | `192.168.10.21 - 192.168.10.254` |
| 20 | Etudiants | `192.168.20.0` | `255.255.255.0` | `192.168.20.1` | `192.168.20.21 - 192.168.20.254` |
| 30 | Serveurs | `192.168.30.0` | `255.255.255.0` | `192.168.30.1` | `192.168.30.21 - 192.168.30.254` |

## Adresses reservees

| Equipement | Interface | Adresse |
| --- | --- | --- |
| R1 | G0/0.10 | `192.168.10.1` |
| R1 | G0/0.20 | `192.168.20.1` |
| R1 | G0/0.30 | `192.168.30.1` |
| Serveur DNS | Carte reseau | `192.168.30.10` |

## Justification

La separation en VLAN limite la diffusion des trames broadcast et organise le reseau par service. Le routage inter-VLAN est centralise sur le routeur R1. Les vingt premieres adresses de chaque reseau sont reservees pour les equipements fixes.
