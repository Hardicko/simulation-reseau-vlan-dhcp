# Procedure Cisco Packet Tracer

## 1. Creer la topologie

Ajouter les equipements suivants :

| Equipement | Nom conseille | Quantite |
| --- | --- | --- |
| Routeur Cisco 2911 | R1 | 1 |
| Switch Cisco 2960 | S1 | 1 |
| PC | PC-ADMIN-1, PC-ADMIN-2 | 2 |
| PC | PC-ETUD-1, PC-ETUD-2 | 2 |
| Serveur | SRV-DNS | 1 |

## 2. Cabler les equipements

| Source | Port | Destination | Port |
| --- | --- | --- | --- |
| R1 | G0/0 | S1 | G0/1 |
| PC-ADMIN-1 | F0 | S1 | F0/1 |
| PC-ADMIN-2 | F0 | S1 | F0/2 |
| PC-ETUD-1 | F0 | S1 | F0/3 |
| PC-ETUD-2 | F0 | S1 | F0/4 |
| SRV-DNS | F0 | S1 | F0/5 |

## 3. Configurer le switch

Ouvrir le terminal de S1 et appliquer la configuration du fichier suivant :

```text
configs/switch-s1.txt
```

Verifier :

```text
show vlan brief
show interfaces trunk
```

## 4. Configurer le routeur

Ouvrir le terminal de R1 et appliquer la configuration du fichier suivant :

```text
configs/routeur-r1.txt
```

Verifier :

```text
show ip interface brief
show ip dhcp pool
show ip dhcp binding
```

## 5. Configurer le serveur DNS

Suivre les instructions du fichier :

```text
configs/serveur-dhcp-dns.md
```

## 6. Configurer les clients

Sur chaque PC :

1. Ouvrir `Desktop > IP Configuration`.
2. Selectionner `DHCP`.
3. Verifier que le PC recoit une adresse correspondant a son VLAN.

## 7. Sauvegarder la simulation

Enregistrer le fichier Packet Tracer sous :

```text
packet-tracer/simulation-reseau-vlan-dhcp.pkt
```

## 8. Point de controle important

Si un PC affiche `0.0.0.0` avec la commande `ipconfig`, il ne recoit pas le DHCP. Dans ce cas, verifier le port du PC sur le switch, le VLAN affecte au port, puis le trunk entre S1 et R1.
